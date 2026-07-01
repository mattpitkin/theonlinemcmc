# Recommendation: sandboxing execution of user-supplied Python

## Status

Recommendation / design proposal. This document does **not** change any
runtime behaviour; it describes how the execution of user-supplied code
should be isolated. It is intended to be discussed and turned into
implementation work.

## Background

The Online MCMC lets a user describe a model, priors, data and a likelihood.
The web front end (`createdata.js`) turns this into two Python files
(`pyfile.py` and `mymodel.py`), POSTs them to `index.php`, which writes them
to disk and runs them:

```php
$pid = shell_exec(sprintf('cd %s && $THEONLINEMCMCPYTHON %s > %s 2>&1 & echo $!', ...));
```

Because the two `.py` files come straight from the client, **the server runs
arbitrary attacker-controlled Python**. All the validation in `createdata.js`
runs in the visitor's browser and can be bypassed by POSTing directly to
`index.php`. The generated code today runs as the web-server user, with that
user's filesystem access, network access, database credentials
(`$TOMDBFILE`) and mail credentials (`$EMAILFILE`).

Input-hardening PRs (path-traversal, command injection, SQL injection and
result-page fixes) reduce the surrounding attack surface, but they do **not**
change the core fact that this application executes untrusted Python. That has
to be contained by isolation, not by trying to validate the code. This
document is the plan for that containment.

## Threat model

Assume the Python that runs is fully hostile and authored by the attacker.
Concretely, we must defend against a job that tries to:

1. Read or exfiltrate secrets (`$TOMDBFILE`, `$EMAILFILE`, TLS keys, other
   users' result directories).
2. Write outside its own result directory (e.g. drop a webshell into the
   document root — the reason result pages must not be `.php`).
3. Make outbound network connections (exfiltration, SSRF to cloud metadata
   endpoints, spam, joining a botnet, using the mail relay).
4. Exhaust resources — CPU, memory, disk, PIDs (fork bomb), or simply run
   forever. Submissions are unauthenticated, so this is also a cheap DoS.
5. Escalate privileges or persist on the host.

## Principle

> Validating arbitrary Python for safety is not feasible. The only robust
> control is to run each job in a disposable, least-privilege sandbox with no
> access to secrets, no network, a private writable scratch directory, and
> hard resource limits — then copy the handful of expected output artefacts
> back out.

## Recommended approach

### Option A (recommended): per-job container executed by a privileged worker

Move execution out of the web request entirely.

1. **Decouple submission from execution.** `index.php` should only persist the
   validated inputs and enqueue a job (a row in a table, or a file in a spool
   directory). It should never call `shell_exec`. A separate long-running
   worker process (systemd service) picks jobs up.

2. **Run each job in a throwaway container**, e.g. `podman`/`docker run --rm`
   (rootless podman preferred), or a `gVisor` (`runsc`) / `nsjact` /
   `bubblewrap` sandbox for stronger isolation. Recommended constraints:

   - `--network none` — no outbound network at all. This alone kills
     exfiltration, SSRF (incl. cloud metadata), and mail abuse.
   - `--read-only` root filesystem, with a single writable bind mount for that
     job's result directory (mounted `nosuid,nodev`), and a small `tmpfs` for
     `/tmp`.
   - `--user` a dedicated non-root, low-privilege UID with **no** access to
     `$TOMDBFILE`/`$EMAILFILE` or other jobs' directories.
   - Drop all Linux capabilities (`--cap-drop=ALL`), `--security-opt
     no-new-privileges`, and a restrictive `seccomp` profile.
   - Resource caps: `--memory`, `--cpus`, `--pids-limit` (stops fork bombs),
     `--ulimit` for file size / open files, and a **wall-clock timeout** on the
     whole run (`timeout(1)` or the orchestrator) so jobs cannot run forever.
   - Only the interpreter plus the scientific stack (bilby, numpy, scipy,
     matplotlib, samplers) is present in the image — no compilers, no
     `curl`/`wget`, no shells beyond what is needed.

3. **The job container must not hold any secrets.** Database writes
   (`database_add_row`) and email sending (`emailresponse`) should be done by
   the trusted worker *after* the sandboxed run finishes, based on a small
   structured status file the job writes (success/failure, error code) — not
   from inside the sandbox. This removes the DB and SMTP credentials from the
   blast radius entirely.

4. **Copy out only expected artefacts.** After the run, the worker copies a
   whitelist of files from the scratch directory into the served results
   directory (the PNG plots, `posterior_samples.txt.gz`, `variables.txt`,
   `pyfile.py`, `mymodel.py`, the generated `index.html`). Nothing else.

### Option B (stronger isolation): microVM per job

For untrusted code, a container shares the host kernel. If kernel isolation is
a concern, run each job in a microVM (Firecracker / QEMU microVM, or
Kata Containers as a near drop-in for the container flow above). Same
constraints as Option A (no network, resource caps, timeout, no secrets),
with a hardware-virtualised boundary. Higher operational cost; choose based on
how exposed the deployment is.

### Defence in depth (do regardless of A or B)

- **Generate the Python server-side from a template** instead of accepting
  `pyfile`/`mymodel` from the client. The user should submit only structured,
  validated fields (model string, prior types and numeric bounds, sampler
  parameters, data). The server re-runs *all* validation and fills a trusted
  template. Sandboxing contains a breakout; server-side generation stops most
  attempts from being expressible in the first place. Note that even a
  server-generated model expression is effectively arbitrary code
  (`numpy`/`eval`-style surface), so this complements but does not replace the
  sandbox.
- **Authenticate and rate-limit submissions**, and cap the number of
  concurrent/queued jobs per client, to bound resource-exhaustion DoS.
- **Run the worker itself unprivileged** (rootless podman) so a container
  escape lands on an already-low-privilege account.
- **Never serve executable files from result directories** — enforce at the
  web-server level (e.g. disable PHP handling under `results/`) in addition to
  writing `index.html` rather than `index.php`.

## Suggested phased rollout

1. Stop serving executable pages from `results/` (web-server config) — quick,
   high value, complements the result-page PR.
2. Move execution off the request path into a queue + worker; wrap the
   existing run in `timeout` + `--network none` + resource limits + a
   dedicated unprivileged UID. This closes the biggest gaps quickly.
3. Move DB/email out of the job and into the trusted worker; strip secrets
   from the job environment.
4. Generate `pyfile.py`/`mymodel.py` server-side from a template.
5. Add authentication / rate limiting; consider microVM isolation if the
   deployment warrants it.

## Explicitly out of scope

- Trying to statically analyse or "sanitise" the submitted Python. This is not
  a reliable control and should not be relied on.
