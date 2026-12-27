# Initramfs and boot repair

Embed Pony in initramfs and troubleshoot boot-stage problems.

## How to

1. Include `busybox` (or `sh`, `awk`, `tar`, `gzip`) and `curl`/`wget` in the
   initramfs.
2. Build a bundle into the initramfs image or copy it as a single file.
3. Run with a writable tmpfs instance path:
   ```sh
   PONY_HOME=/run/pony /usr/bin/pony --mode plan -p "Inspect boot logs and identify the failed stage."
   ```
4. Apply approved fixes with an explicit build-mode prompt or `--exec`.

## Notes

- The bundle is ~100 KB and needs no Node/Python runtime.
- Use `plan` mode for read-only diagnosis before changing boot files.
