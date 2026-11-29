# AJie firmware downloads (mirror)

Prebuilt firmware images of [AJie](https://github.com/xyc0677/ajie-firmware), a reading firmware for the Read Pico (小纸 Pico, ESP32-S3) board.
This repository only holds the binary files so that they can be served through jsDelivr and similar CDNs for the browser installer at https://veradroid.wenjin.jp/ajie (useful where GitHub release downloads or the main site are slow).

小纸 Pico 的 AJie 固件下载镜像：只放固件文件，供网页安装器通过 jsDelivr 等 CDN 下载（国内网络直连官网或 GitHub Release 较慢时使用）。

- Files: `AJie-<version>-{bootloader,partition-table,app,otadata,assets}.bin`, flashed at 0x0, 0x8000, 0x10000, 0xD10000, 0xD20000. Check them with `SHA256SUMS`.
- 请使用网页安装器，或用源码仓库里的 `tools/flash_ajie.sh` 刷机，不要整片擦除，也不要写合并镜像，否则会清空设置。
- Source, credits and licenses of every third-party part: https://github.com/xyc0677/ajie-firmware (see `NOTICE` and `THIRD_PARTY.md`). License: Apache-2.0 (copy in `LICENSE`).
