# Docker-isolated swarm with the bundle script

**Pattern:** one agent = one container. A supervisor starts as many isolated
worker containers as needed; each worker has its own `PONY_HOME`, work directory,
network policy, resource limits, and access rules.

This gives a portable way to run a large fleet of Pony agents: the single-file
~100 KB bundle is the runtime image payload, while Docker provides the isolation
boundary around every agent. Scaling is limited only by host resources and the
chosen orchestration layer, not by Pony-specific state.

## 1. Build a minimal worker image

Copy the bundle into a small POSIX image and make it the entrypoint:

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache curl
COPY pony-bundle /usr/local/bin/pony-bundle
RUN chmod 700 /usr/local/bin/pony-bundle
USER 10001:10001
ENTRYPOINT ["/usr/local/bin/pony-bundle"]
```

```sh
./bin/pony --bundle ./pony-bundle
docker build -t pony-bundle:latest .
```

The image contains only the bundle and minimal POSIX utilities. Pony extracts its
runtime and configuration into the container's `PONY_HOME` on first use.

## 2. Run one agent in one container

Create one private host directory per agent so state and secrets do not mix:

```sh
A=01
install -d -m 700 "/srv/pony/agents/$A" "/srv/pony/work/$A"

docker run --rm --name "pony-agent-$A" \
  --user "$(id -u):$(id -g)" \
  --read-only --tmpfs /tmp:rw,nosuid,nodev,size=64m \
  --cap-drop ALL --security-opt no-new-privileges \
  --memory 512m --cpus 1 --pids-limit 128 \
  --network pony-swarm-net \
  -v "/srv/pony/agents/$A:/data/pony:rw" \
  -v "/srv/pony/work/$A:/work:rw" \
  -w /work -e PONY_HOME=/data/pony -e TMPDIR=/tmp \
  pony-bundle:latest --no-session-output -q --mode plan \
  -p "Inspect the workspace and report risks without modifying files."
```

The container needs write access only to its own `PONY_HOME` and work directory.
The `--user` mapping keeps the container UID aligned with the host-owned bind
mounts; alternatively chown the directories to the image UID `10001`. The bundle
itself can stay in the read-only image layer.

## 3. Scale to many agents

Each worker is independent: use a unique container name, `PONY_HOME` directory,
work directory, limits, and policy. A host-side supervisor or CI job can launch
containers in parallel:

```sh
for i in $(seq -w 1 50); do
  install -d -m 700 "/srv/pony/agents/$i" "/srv/pony/work/$i"
  docker run -d --name "pony-agent-$i" \
    --user "$(id -u):$(id -g)" \
    --read-only --tmpfs /tmp:rw,nosuid,nodev,size=64m \
    --cap-drop ALL --security-opt no-new-privileges \
    --memory 512m --cpus 1 --pids-limit 128 \
    --network pony-swarm-net \
    -v "/srv/pony/agents/$i:/data/pony:rw" \
    -v "/srv/pony/work/$i:/work:rw" \
    -w /work -e PONY_HOME=/data/pony -e TMPDIR=/tmp \
    pony-bundle:latest --no-session-output -q \
    -p "Solve the assigned task in /work and report the result." &
done
wait
```

For larger deployments, the same pattern maps directly to Docker Compose,
Kubernetes Jobs/Deployments, or a custom supervisor: one container per agent,
one `PONY_HOME` volume per agent, and explicit controller/worker boundaries.

## 4. Control access and isolation per container

Every dimension can be tuned independently:

- **Filesystem:** read-only root filesystem, tmpfs `/tmp`, only the agent's work
  directory mounted read-write; mount shared inputs read-only.
- **Process/runtime:** non-root user, `--cap-drop ALL`,
  `--security-opt no-new-privileges`, `--pids-limit`, CPU and memory limits.
- **Network:** `--network none` for offline workers, dedicated isolated bridge
  networks per class of agents, or filtered egress proxies for controlled model
  and package access.
- **Pony tools:** `PONY_TOOLS_ENABLE` / `PONY_TOOLS_DISABLE`, `--mode plan`
  for read-only agents, `--max-iter`, `--max-tool-calls`, and token limits.
- **Configuration and secrets:** per-agent `PONY_HOME` can hold an isolated
  config, skills, extensions, systems, secrets, and session state. If workers
  need different credentials, build role-specific bundles or seed per-agent
  `PONY_HOME` directories instead of sharing one secret-bearing bundle.
- **Coordination:** share only explicit work/artifact volumes; keep each
  `PONY_HOME` private. Do not expose the Docker socket to worker containers
  unless the worker is explicitly a trusted controller.

## 5. Swarm roles

- **Worker containers:** one Pony agent each, minimum privileges, isolated
  network and storage.
- **Controller/supervisor:** host process or separate container that launches
  workers, assigns tasks, collects artifacts, and enforces retries/cancellation.
- **Optional shared volume:** artifact exchange only; never place unrelated
  workers' secrets or session histories there.

This produces a horizontally scalable swarm with per-agent isolation and
fine-grained control over what each agent can read, write, execute, and reach.
