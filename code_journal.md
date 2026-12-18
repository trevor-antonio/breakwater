Breakwater: Breakwater: 12/17/2026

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



## 12/17/2026

Day one. I created the repo with git init -b main, wired the SSH remote, made the first push with -u to set the upstream, and added tests/test_isolation.py.

Design decisions so far:

API contract: POST /jobs (model, prompt batch, config) returns a job ID with status queued. GET /jobs/{id} returns the status. GET /jobs/{id}/results returns outputs only after the job finishes, and a 409 Conflict while it's still running. There's also a cancel endpoint, which returns 409 if the job is already finished.
State machine: queued → running → completed / failed / cancelled. All three terminal states trigger teardown.
Backend: rootful Docker with gVisor (runsc) as the runtime. gVisor puts a user-space kernel between the model and the host kernel. I chose it over rootless + gVisor because of rough edges there. Google's GKE Sandbox runs the same pattern. Kubernetes is ruled out as scope creep, and Kata/Firecracker wait until agents run code. Driftline doesn't know which backend is underneath, so swapping one in later won't touch it.
Hardening: "No Rogue Container Unleashes Nasty Little Gremlins." Network none, Read-only root filesystem, Capabilities dropped (default deny), non-root User, No new privileges, resource Limits plus a timeout, and gVisor.
Outputs: written incrementally to a mounted volume as they're generated, so a cancel or crash still keeps the partial outputs.
Two-phase teardown: compute teardown is automatic, and the ephemeral container is removed after every job. The output wipe is manual and needs my approval per batch, after the audit. Running a fresh container per job means a clean slate, reproducible runs, a limited blast radius, and no foothold that survives into the next job.
Guardrails to build: orphan reconciliation (a reaper that uses job-ID labels on containers), idle VM auto-shutdown, a billing alert, and Docker log rotation.

Things I learned: images vs. containers vs. volumes (the Banksy pop-up), user namespaces (the store manager badge), Linux capabilities and checking CapEff in /proc/self/status.

Next: .gitignore, .env, docs/ (design doc, threat model, ADRs), then the first isolation test, no egress.