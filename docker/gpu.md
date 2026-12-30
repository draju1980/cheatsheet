# GPUs in Docker

[Back to Docker](README.md)

The driver belongs to the **host**. The image brings CUDA. The NVIDIA Container Toolkit connects the two.

## Set it up

1. Driver on the host. `nvidia-smi` must work there first.
2. The toolkit, on Ubuntu and Debian:

   ```bash
   curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
     | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
   curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
     | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
     | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
   sudo apt-get update
   sudo apt-get install -y nvidia-container-toolkit
   ```

3. Tell Docker. This writes into `/etc/docker/daemon.json`:

   ```bash
   sudo nvidia-ctk runtime configure --runtime=docker
   sudo systemctl restart docker
   ```

4. Test: `docker run --rm --gpus all ubuntu:24.04 nvidia-smi`

Hold the version of driver and toolkit on production machines, and update both on purpose. An update of the driver at night breaks running containers.

## Run

| Flag | Use |
|---|---|
| `--gpus all` | All cards |
| `--gpus 2` | Any two |
| `--gpus '"device=0,2"'` | These two. Both kinds of quotes are needed |
| `--gpus '"device=GPU-ba74caf3"'` | By UUID, from `nvidia-smi -L`. The numbers can change after a reboot |
| `--shm-size 8g` or `--ipc=host` | PyTorch workers need much shared memory. Prefer `--shm-size` |
| `--ulimit memlock=-1` | For several cards or InfiniBand |

In Compose:

```yaml
services:
  train:
    image: registry.example.com/ml/train:3
    shm_size: 8gb
    volumes:
      - models:/models
    deploy:
      resources:
        limits:
          memory: 64G
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]
volumes:
  models:
```

Use `count: 1` in place of `device_ids` when any card will do. Not both.

## Look

```bash
nvidia-smi                                                                        # host: cards and processes
nvidia-smi --query-gpu=index,name,memory.used,memory.total,utilization.gpu,temperature.gpu --format=csv
nvidia-smi --query-compute-apps=pid,used_memory --format=csv
nvidia-smi dmon -s pucm                                                           # goes on
```

Which container is this process? `docker ps -q | xargs docker inspect -f '{{.State.Pid}} {{.Name}}'`, or `cat /proc/PID/cgroup`.

For Prometheus: the DCGM exporter. Watch memory, temperature, and Xid errors in `dmesg`: they often mean broken hardware.

## Share a card

Docker does **not** limit GPU memory. Two containers on one card can take each other's memory, and both see it all.

| Way | Is |
|---|---|
| MIG | The card is cut in hardware (A100, H100 and newer). **The only real wall** between users. Then `--gpus '"device=MIG-..."'` |
| MPS | Several processes work at the same time. For your own jobs |
| Nothing | They take turns. Set a limit in the program, such as `--gpu-memory-utilization 0.45` in vLLM |

## In Swarm

`devices` and `--gpus` do not work in a stack. Swarm knows only "generic resources": you tell it the names of the cards, and it gives them out.

1. `/etc/docker/daemon.json` on the GPU node, with the UUIDs from `nvidia-smi -L`:

   ```json
   {
     "default-runtime": "nvidia",
     "runtimes": { "nvidia": { "path": "nvidia-container-runtime" } },
     "node-generic-resources": [
       "NVIDIA-GPU=GPU-ba74caf3-0000-0000-0000-000000000001",
       "NVIDIA-GPU=GPU-ba74caf3-0000-0000-0000-000000000002"
     ]
   }
   ```

2. In `/etc/nvidia-container-runtime/config.toml`: `swarm-resource = "DOCKER_RESOURCE_NVIDIA-GPU"`. The part after `DOCKER_RESOURCE_` is the name from above.
3. `sudo systemctl restart docker`, and look: `docker node inspect NODE -f '{{json .Description.Resources.GenericResources}}'`
4. In the stack file:

   ```yaml
   services:
     infer:
       image: registry.example.com/ml/infer:3
       deploy:
         replicas: 2
         update_config:
           order: stop-first
         resources:
           reservations:
             generic_resources:
               - discrete_resource_spec:
                   kind: NVIDIA-GPU
                   value: 1
   ```

Each task gets its own card, as the variable `DOCKER_RESOURCE_NVIDIA-GPU`. More replicas than cards stay `Pending` with `insufficient resources`. With `start-first` an update waits for ever, because no card is free.

For many GPU jobs, Kubernetes with the GPU Operator is the better place.

## Security

- The toolkit runs as root for each container, and had holes with which a container could break out to the host. **Keep it patched**, and run only images that you trust on GPU machines.
- `default-runtime: nvidia` gives every container on this node the chance to ask for a card, with `NVIDIA_VISIBLE_DEVICES=all`. Images can set this by themselves. So do not run other people's containers there.
- `--gpus` does not need `--privileged`.
- Images with models are often huge, and contain code. Prefer `safetensors` to pickle files.

## Problems

| Message | Fix |
|---|---|
| `could not select device driver "" with capabilities: [[gpu]]` | Toolkit missing, or Docker not restarted |
| `nvidia-smi has failed because it couldn't communicate with the NVIDIA driver` | Problem on the host, often after a kernel update. Reboot, or DKMS did not build |
| `Driver/library version mismatch` | Driver was updated, the old one is still loaded. Reboot |
| `Failed to initialize NVML: Unknown Error` after some hours | `systemctl daemon-reload` took the card away. Restart the container. For ever: give the devices with `--device /dev/nvidia0 --device /dev/nvidiactl --device /dev/nvidia-uvm` too |
| `CUDA error: no kernel image is available` | The CUDA version in the image is too old for this card |
| `CUDA out of memory` | Who else is on the card? `nvidia-smi` |
| `Bus error` in a DataLoader | `--shm-size` |
