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

## 12/26/2026


Where I struggled:
- I insisted we'd already tested N before I realized we hadn't.
- I said the id output proved R. It only proved U. I was mixing up the root user with the root filesystem, and I thought the tmpfs flag controlled the non-root user. USER in the Dockerfile does that.
- I didn't get why --read-only gave me no output. Docker applies flags silently. I only see what the command at the end prints.
- I couldn't come up with the test for R myself. I had to be told that --read-only blocks writes.
- When swapping id for touch, I asked if I should write uid=999. That's output, not a command.
- I reported that the touch test ran with no error. It did error, and the error was the pass.
- I predicted a 403 for the network test. Wrong layer: HTTP codes come from a server, and nothing ever left the container.

Proved R (read-only root filesystem) and N (network none) in a live container.

Correction: my 12/19–12/20 entry said N was verified. It wasn't. That run only printed the user ID, so it proved U. N was configured, not proven.

Evidence:
- R: touch /test.txt failed with "Read-only file system". That wording matters. "Permission denied" would have meant U blocked the write, not R.
- N: a Python TCP connection to 1.1.1.1:443 failed with "OSError: [Errno 101] Network is unreachable".
- N, positive control: same command without --network none printed CONNECTED, so the flag is what blocks egress.

Things I learned:
- Configured is not proven. Hardening is silent until something violates it.
- A negative test tries the forbidden thing and checks that it's blocked for the right reason.
- HTTP status codes come from a server. With no network, the kernel refuses first, so it's an OSError.

Architecture vs. syntax: the testing pattern landed. The test commands were given to me, and I ran them and interpreted the results.

Next: prove C (capabilities dropped), then turn these checks into pytest tests in tests/test_isolation.py that run before every eval batch.

### Course correction: effectiveness evals and Warm Leads

I changed the plan today. I'm adding effectiveness evals alongside the harm evals, starting with Warm Leads, my AI buyer-intake feature for real estate agents.

Why: I want to show clients data on how well a feature works before it ships, not AI hype. My first AI role also probably won't be pure safety evals, so I want both skills. This isn't me leaving safety work. Harm evals stay on the roadmap.

What changed:
- Driftline does all the scoring and stores every score. One output can be scored on effectiveness, safety and security. In November I had this the other way around: Breakwater would test effectiveness, and Driftline would stay safety only.
- Breakwater runs harm-eval jobs in an ephemeral sandbox. It never scores anything.
- Warm Leads stays outside Breakwater for now, because it calls a hosted model API. Network none stays, with no holes punched in the isolation for it.

How I'm splitting the work:
- I build the eval harness by hand, including the golden set and the scorers. If the same AI writes the feature and its test, they can share blind spots.
- Claude Code builds Warm Leads, and I debug it.

Target: a client demo with test results beside it by February 28, and pitching from March 1.

Tradeoff: if February gets too tight, harm eval runs slip to April so the pitch date holds.

Open question: do scores get their own Postgres table, or a column per metric on the results table? I need to answer that before January 18.

## 12/27/2026

Where I struggled:
- I didn't know what any of the five Cap lines meant when I first ran the command. I had to look them up and have them explained before the output made sense.
- I didn't connect the flag to the readout. I was searching for CapInh and CapBnd when the thing I needed was --cap-drop=ALL.
- I read "cap-drop" as dropping one of my flags. It means adding a flag that drops capabilities.
- I'm still shaky on inheritable vs. permitted.
- Continuing (12/21, 12/26): knowing which layer does what. On 12/21, C was a weak spot. On 12/26, I credited R for what U did. Today, the check I'd planned for C (CapEff) would have credited C for what U did.

Proved C (capabilities dropped) in a live container.

Evidence (grep Cap /proc/self/status):
- Without --cap-drop=ALL: CapBnd ended in a80425fb, Docker's default set.
- With --cap-drop=ALL: CapBnd was all zeros.
- CapEff was zero both times, because USER sandbox already makes the process non-root. That's U, not C.

Correction: my 12/17 entry says to check CapEff. On a non-root container that's a false pass. CapBnd is the line that proves C.

Things I learned:
- Capabilities are root's power split into separate permissions.
- CapEff is what the process can use right now. CapBnd is the most it could ever get.
- An empty bounding set means a setuid-root binary has no capabilities to hand an attacker.
- The flag is the control. /proc/self/status is the readout.

Architecture vs. syntax: control vs. readout is clearer now. The grep command was given to me. I found --cap-drop=ALL and added it myself.

Next: gVisor, then rerun the R, N and C checks under runsc.

### Later on 12/27: gVisor

Where I struggled:
- I flipped between rootless and rootful, partly on bad information. I went for rootless because I believed it was the more secure option with gVisor.
- I thought going rootful meant losing gVisor and U. The daemon, the runtime and the container user are three separate choices.
- I read runc as "running as root." It's a runtime.
- Continuing (12/21, 12/26, earlier today): knowing which layer does what.

What happened:
- My Docker was rootless, but my 12/17 design said rootful. So R, N, U and C were proven on rootless + runc, not on the design.
- Rootless + runsc failed: "systemd error: Interactive authentication required." It couldn't create the cgroup, and cgroups enforce L.
- Decision: rootful + gVisor. The workaround drops resource limits, and a gVisor maintainer recommends running it as root.

Evidence:
- gVisor release-20261226.0, installed from the checksum-verified archive.
- With --runtime=runsc on the rootful daemon, uname -r returned 4.19.0-gvisor.

Not proven yet: R, N, U and C on rootful + runsc, and the runc control for uname -r.

Next: rerun those checks, then write the ADR.