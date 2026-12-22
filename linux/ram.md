# RAM and swap

[Back to Linux](README.md)

## Check memory

| Command | Use |
| --- | --- |
| `free -h` | Read `available`, not `free` |
| `vmstat 1` | `si`/`so` above 0 every second = swapping |
| `ps aux --sort=-%mem` | Biggest memory users first |
| `cat /proc/PID/oom_score` | Highest score is killed first |
| `swapon --show` | Active swap |

- **RSS** is the real RAM in use. **VSZ** is only reserved, so ignore it.
- Low `free` is normal: Linux uses spare RAM as disk cache and gives it back when apps need it.
- Trouble is low `available` together with active swapping.

## Add 2 GB of swap

Swap is a safety net for short spikes, not extra RAM.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
```

## Runbook: killed by the OOM killer

```bash
systemctl status SERVICE                           # status=9/KILL
sudo dmesg -T | grep -i "killed process"
sudo systemctl edit SERVICE                        # add: [Service] MemoryMax=2G
sudo systemctl restart SERVICE
```

Then find the leak or oversized heap, and alert on low available memory.
