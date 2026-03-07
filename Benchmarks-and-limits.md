# How frequently does an individual system tend to emit log entries?

* EC2 instance serving as a lightly-loaded IRC bouncer
  * 636,638 entries over 430 days ~= 1500 entries per day
  * 850 MB JSON, 700 MB native
* Opentrons Flex with a service stuck in a crash loop
  * ~2,400,000 entries per day
* Random (probably more lightly-used) Opentrons Flex in the office
  * 1,408,012 entries over 24 days ~= 58,667 entries per day

# Export format comparison

| Format | File size | Time to save log on Opentrons Flex or OT-2 | Download time over Wi-Fi |
| ------ | --------- | ------------------------------- | ------------------------ |
| `--format=json` | ~1.3 GB | ~5.5 min (~4 MB/s) | ~1 min (~17.6 MB/s) |
| `--format=export` | ~1.2 GB | ~2 min (~10 MB/s) | ~1 min (~17.6 MB/s) |