---
name: remote-gpu-experiments
description: "Run ML workloads on remote GPU hosts over SSH or a scheduler: inspect the environment, transfer code and data, launch and monitor jobs, and retrieve results."
---

# Remote GPU Experiments

- Run anything longer than one line on a remote host or container as a script file. Write it locally, copy it over, and run it with `ssh host bash <file>` or `docker exec <container> bash <file>`. Don't nest quoting across the local shell, `ssh`, `docker exec`, and `bash -c` or inline heredocs.
- Check the local toolchain as well as the remote one. A macOS controller has zsh and BSD tools, so GNU-only flags such as `find -printf` or `sed -i` without a suffix fail locally.
- Run long jobs under something that outlives the SSH session (`tmux`, or the cluster's scheduler), with stdout and stderr in durable logs. After launching, give the commands to inspect, attach to, and stop the job.
- Validate credentials and launch-critical config from the path the remote worker will read after transfer, with one minimal real request through the same integration. A source-side check can't catch transfer corruption. Never print secrets.
- In probe scripts, guard multiprocessing entry points (inference engines that spawn workers) with `if __name__ == "__main__":`.
- Check and report the exit status of every verification step. A failed or skipped check blocks the claim it supports; don't infer success from partial output.
