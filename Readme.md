# Linux Server CPU Utilization Troubleshooting

## Question

### **Q1.** A Linux server CPU utilization is 100%. How do you troubleshoot it?

## Sample Answer

> I first identify which process is consuming CPU. I use `top` or `htop` to identify the process, then investigate its resource consumption and application logs. I check whether the issue is related to application traffic, a stuck process, or a recent deployment. After identifying the root cause, I take corrective action and monitor the server.

## Real-World DevOps Scenario

A production server alert reports:

> **Production Alert:** The server is running very slowly.

As a DevOps engineer, troubleshoot the issue in the following order:

| Step | Command | Purpose |
|---:|---|---|
| 1 | `uptime` | Check server uptime and load average |
| 2 | `top` | Check real-time CPU and memory usage |
| 3 | `ps aux --sort=-%cpu \| head` | Identify CPU-heavy processes |
| 4 | `free -h` | Check available memory |
| 5 | `df -h` | Check whether disk space is running low |
| 6 | `journalctl -xe` | Investigate recent system errors |

```bash
uptime
top
ps aux --sort=-%cpu | head
free -h
df -h
journalctl -xe
```

## Interview Tips

- These six commands are frequently useful in Linux administration, DevOps, and production-support interviews.
- Use them to quickly isolate the likely cause of degraded server performance.

## Quick Reference

| Command | What It Checks |
|---|---|
| `top` | CPU usage and active processes |
| `free` | Memory usage |
| `df` | Disk usage |
| `uptime` | Server uptime and load |
| `journalctl` | System and service logs |
