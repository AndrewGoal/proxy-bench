# proxy-bench

Benchmark every node in a Clash / Mihomo (Clash Verge Rev) group by **real download
throughput**, keep a local daily record, and push the fastest nodes to **Bark**.

Instead of latency-based tests (which say nothing about how fast a node actually
downloads), each node gets a temporary download for a few seconds. Bandwidth
hogs and dead nodes are exposed in one pass.

```
===== 2026-12-11 (34/51 alive) vs yesterday =====
  61.1 MB/s ████████████████████ 香港 HK04 - 香港 [vless tls xhttp] (优选)  ─
  61.1 MB/s ████████████████████ 日本 JP05 - 日本大阪 [vless tls xhttp] (优选)  ▲ 16.1
  61.1 MB/s ████████████████████ 日本 JP08 - 日本东京 [vless tls xhttp] (优选)  ─
  ...
```

## Requirements

- Clash Verge Rev (or any Mihomo build) with its controller socket reachable
- `curl`, `jq`, `python3`, `aria2c` (16 connections used per benchmark)
- Optional: a Bark notifier script (see below)

## Usage

```bash
./proxy-bench            # benchmark every node (~6s per node)
./proxy-bench show       # last day ranking, with speed bars
./proxy-bench show 7     # last 7 days
```

## Configuration

Everything is overridable via environment variables (see the header of the
script):

| Variable | Default | Meaning |
|---|---|---|
| `CLASH_SOCK` | Verge Rev per-uid socket | Mihomo controller socket |
| `PROXY_BENCH_GROUP` | 流量用不完线路 | Group that holds your nodes |
| `PROXY_BENCH_SELECTOR` | 手动切换 | Selector the group routes through |
| `PROXY_BENCH_TARGET` | auto | Fixed benchmark URL (otherwise auto-resolved from pacman's biggest package, so it follows version bumps) |
| `PROXY_BENCH_DURATION` | 5 | Download seconds per node |
| `PROXY_BENCH_TOP_N` | 5 | Nodes shown in the Bark push |
| `PROXY_BENCH_KEEP_DAYS` | 30 | Local history retention |
| `PROXY_BENCH_BARK` | 1 | Set `0` to skip Bark |
| `PROXY_BENCH_BARK_CMD` | `~/bin/bark-notify.sh` | Notifier command, receives `<body>` then args |

**Bark**: the default notifier is a personal script with retry, offline queue
and auto-flush. Any command works — it just needs to accept the message as the
first argument and remaining options after it. Without one, the script still
runs and only skips the push.

## Daily run (systemd user timer)

```bash
# proxy-bench.service
[Unit]
Description=Proxy node speed benchmark

[Service]
Type=oneshot
ExecStart=%h/bin/proxy-bench

# proxy-bench.timer
[Unit]
Description=Daily proxy benchmark at 07:00

[Timer]
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl --user enable --now proxy-bench.timer
```

With `loginctl enable-linger $USER`, the timer survives reboots.

## Notes

- The selector is restored to its original value when the run ends (even on
  failure — the script traps EXIT).
- `PROXY_BENCH_TARGET` auto-detection needs pacman; without it (or with a
  custom URL) make sure the URL is a large, stable file — a big `.pkg.tar.zst`,
  an ISO, or a CDN test file all work.
- Results are plain JSON at `~/.local/share/proxy-bench/YYYY-MM-DD.json`:
  `{date, target, alive, results: [{node, mbps}]}`.

## 中文说明

- `proxy-bench`：测速（逐个切换分组里的节点，下载 5 秒测吞吐，跑完自动恢复原节点）
- `proxy-bench show [N]`：查看最近 N 天排名，带速度条和昨日对比（▲▼─）
- 结果存在 `~/.local/share/proxy-bench/`，Bark 推送前 5 名；定时任务见上文
- 默认适配 Clash Verge Rev 的分组结构，其他内核用环境变量改 GROUP / SELECTOR 即可

## License

MIT