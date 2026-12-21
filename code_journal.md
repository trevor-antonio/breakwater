Breakwater: Breakwater:

## 12/17/2026

Day one. I created the repo with git init -b main, wired the SSH remote, made the first push with -u to set the upstream, and added tests/test_isolation.py.

Design decisions so far:

API contract: POST /jobs (model, prompt batch, config) returns a job ID with status queued. GET /jobs/{id} returns the status. GET /jobs/{id}/results returns outputs only after the job finishes, and a 409 Conflict while itâ€™s still running. Thereâ€™s also a cancel endpoint, which returns 409 if the job is already finished.
State machine: queued â†’ running â†’ completed / failed / cancelled. All three terminal states trigger teardown.
Backend: rootful Docker with gVisor (runsc) as the runtime. gVisor puts a user-space kernel between the model and the host kernel. I chose it over rootless + gVisor because of rough edges there. Googleâ€™s GKE Sandbox runs the same pattern. Kubernetes is ruled out as scope creep, and Kata/Firecracker wait until agents run code. Driftline doesnâ€™t know which backend is underneath, so swapping one in later wonâ€™t touch it.
Hardening: â€œNo Rogue Container Unleashes Nasty Little Gremlins.â€ Network none, Read-only root filesystem, Capabilities dropped (default deny), non-root User, No new privileges, resource Limits plus a timeout, and gVisor.
Outputs: written incrementally to a mounted volume as theyâ€™re generated, so a cancel or crash still keeps the partial outputs.
Two-phase teardown: compute teardown is automatic, and the ephemeral container is removed after every job. The output wipe is manual and needs my approval per batch, after the audit. Running a fresh container per job means a clean slate, reproducible runs, a limited blast radius, and no foothold that survives into the next job.
Guardrails to build: orphan reconciliation (a reaper that uses job-ID labels on containers), idle VM auto-shutdown, a billing alert, and Docker log rotation.
Things I learned: images vs. containers vs. volumes (the Banksy pop-up), user namespaces (the store manager badge), Linux capabilities and checking CapEff in /proc/self/status.

Next: .gitignore, .env, docs/ (design doc, threat model, ADRs), then the first isolation test, no egress.



## 12/19–12/20/2026

Two sick-day Pomodoros, and the first sandbox container is up.

I created sandbox/Dockerfile on python:3.12-slim. It makes a system group (sandboxgrp) and a system user (sandbox) with useradd --system and a nologin shell, then drops privileges with USER sandbox. I built it as breakwater-sandbox and ran it with docker run --rm --network none breakwater-sandbox id. Output: uid=999(sandbox) gid=999(sandboxgrp). It's not running as root, so the U and N of "No Rogue Container Unleashes Nasty Little Gremlins" are verified in a live container.

Things I learned:
- Containers run as root (UID 0) by default. On rootful Docker, container root is host root, so an escape means privilege escalation onto my machine. A non-root user enforces least privilege.
- The kernel cares about UIDs, not names. --system auto-assigns IDs from the system range (under 1000).
- The login shell lives in /etc/passwd. Pointing it at /usr/sbin/nologin makes the account a dead end: it can run processes, but nothing can get an interactive session as it.
- In useradd, flags come in flag + value pairs (--gid sandboxgrp). The bare word at the end is the user being created. I renamed the group sandboxgrp so it doesn't read like the user.
- A \ line continuation has to be the very last character on the line. A trailing space breaks it.
- Failure points after switching to non-root: write to a mounted volume or tmpfs, not next to the code; do installs at build time above USER; match UIDs on mounted volumes and never chmod 777; pair non-root with cap drop, no-new-privileges and a read-only root. Low ports don't apply to Breakwater because --network none means no ports at all.
- Tools (what the model can call) are not dependencies (what the container needs to run the model). pip installs still go above USER.

Next: add the rest of the hardening flags (read-only root + tmpfs, cap-drop ALL, no-new-privileges, resource limits), then the first isolation test, no egress. Docs (design doc, threat model, ADRs) are still on the list.

## 12/21/2026

Sick-day Pomodoro, day 3 of the cold. I started on R (read-only root filesystem) for the sandbox container.

Drill: I recited "No Rogue Container Unleashes Nasty Little Gremlins" about 70% cold and 30% from notes. Weak spots: what C and L actually block. C is default deny: the process starts with zero Linux capabilities. L covers both resource exhaustion (memory, CPU, PID limits against fork bombs) and the timeout for hung jobs.

Built the run command:
docker run --rm --read-only --mount type=tmpfs,dst=/tmp,tmpfs-size=64m --network none breakwater-sandbox id

I wrote the structure and flag order myself, and needed help with the last syntax fix (the tmpfs-size key). Not yet run or verified.

Things I learned:

docker run [Docker flags] IMAGE [command]. Anything after the image name goes to the container. Putting --read-only after id would hand it to id as an argument, and the hardening would silently never apply.
--read-only locks the whole root filesystem. A tmpfs at /tmp is the only scratch space, and it lives in RAM, so it's gone at compute teardown with nothing on disk to wipe.
Raw model outputs never go to the tmpfs. They go to the mounted outputs volume, because they have to survive until my audit and per-batch deletion approval. tmpfs is gone at teardown; the volume is gone only when I approve.
Size-cap the tmpfs (64m), or a process can eat host RAM through /tmp. That's an L problem hiding inside R.
A mount shadows whatever the image had at that path, but only while it's mounted. The files are still in the image layers. Shadowing isn't deletion and isn't a security control, so secrets come in at runtime, never baked into an image.
I'm preferring --mount over --tmpfs because it's explicit key=value syntax that's easier to review. The two have different option names (tmpfs-size vs size), documented in separate tables.
Swarm is Docker's built-in cluster orchestrator. Not relevant to Breakwater.
The --mount value has to be one unbroken string: commas, no spaces, since the shell splits on spaces.

Architecture vs. syntax: the concepts landed (why read-only, why tmpfs vs volume, flag order). The syntax inside --mount needs more reps.