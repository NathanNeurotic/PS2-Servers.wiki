# PS2 Servers Edge & OpenWrt Routers

**PS2 Servers Edge** (`ps2servers-edge`) is a statically linked Go binary for embedded devices: OpenWrt routers, Raspberry Pi boards, ARM/x86 NAS units, and minimal Linux servers. It requires no Python installation and stays under ~25 MB RAM during transfers.

## Edge Features

* **`udpfs`:** File and optional `--block-device` serving (`62966`), automatic Standard/Modulo detection, concurrent peers, CSO/ZSO decompression.
* **`smb`:** Guest SMBv1 sharing (default port `1111`), share mapping (`--share games=/srv/ps2`), optional `--status-port`.
* **`udpbd`:** Block device serving on UDP `48573` (`--image`).
* **`webui`:** Responsive HTTP management dashboard (default `http://127.0.0.1:8082`). LAN bindings (`--bind 0.0.0.0`) enforce `--auth-pass` authentication.

## Pick the Right Binary

Run `uname -m` on the target device (or `opkg print-architecture` on OpenWrt routers to distinguish `mipsel` little-endian MT7621 from `mips` big-endian `ath79`) and match it against the table in [[Downloads-and-Releases|Downloads & Releases]].

```sh
tar -xzf PS2ServersEdge-<version>-arm64-pi3-pi4-pi5-nas.tar.gz
cd PS2ServersEdge-<version>-arm64-pi3-pi4-pi5-nas
./ps2servers-edge udpfs --root /srv/ps2
```

## OpenWrt & systemd Deployment

* **OpenWrt (`packaging/openwrt/`):** Builds `.ipk` packages with `procd` init scripts running unprivileged as `ps2edge` (`option run_as_root '0'`) and UCI config in `/etc/config/ps2servers-edge`.
* **Linux systemd / Docker (`packaging/systemd/`, `packaging/docker/`):** Preconfigured unit templates (`ps2servers-edge@.service`) and read-only container definitions are included in the repository.

See `docs/EDGE.md`, `docs/EDGE-WHICH-BUILD.md`, and `docs/OPENWRT.md` in the repository for full CLI flags and OpenWrt SDK build steps.
