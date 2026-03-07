* EC2 instance serving as a lightly-loaded IRC bouncer
  * 636638 log entries over 430 days ~= 1500 entries per day
  * 850 MB JSON, 700 MB native

# Export format comparison

| Format | File size | Time to save log on host device | Download time over Wi-Fi |
| ------ | --------- | ------------------------------- | ------------------------ |
| `--format=json` | ~1.3 GB | ~5.5 min (~4 MB/s) | ~1 min (~17.6 MB/s) |
| `--format=export` | ~1.2 GB | ~2 min (~10 MB/s) | ~1 min (~17.6 MB/s) |