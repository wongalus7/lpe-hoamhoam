# lpe-hoamhoam

Kumpulan exploit LPE Linux, sudah di-build statis. Jalan lewat menu yang nyocokin versi kernel dulu, jadi yang di luar range otomatis dilewati.

Cuma buat belajar. Exploit bukan karya gue, semua dari penulis aslinya.

## Isi

- `run.sh` - menu, filter kernel, cek prasyarat
- `build.sh` - clone source dan build semua jadi statis, tanpa argumen
- `file/` - binary hasil build

## Pakai

```bash
git clone https://github.com/wongalus7/lpe-hoamhoam && cd lpe-hoamhoam && ./build.sh && ./run.sh
```

Kalau binary sudah ada:

```bash
./run.sh
```

Tanpa menu:

```bash
./run.sh --all
```

Cuma lihat rencana, nggak eksekusi:

```bash
./run.sh --dry
```

Opsi lain: `--force` (abaikan filter kernel), `--no-tty` (tanpa prompt password), `-h`.

Timeout 180 detik per exploit, ubah pakai `TIMEOUT=60 ./run.sh`. Ctrl-C sekali lewati, dua kali batal. Kalau root dapat, runner berhenti dan nyetak file setuid baru di `/tmp`, `/var/tmp`, `/dev/shm`.

## Butuh

Linux x86_64, bash, coreutils. Buat build: git, gcc, make, libc statis, internet. Buat exploit bersudo: akses sudo.

Sebagian exploit butuh modul kernel (`nf_tables`, `overlay`, `rds`, `cls_route`, `ip_tables`). Kalau belum ada, entri ditandai `[!]`, tetap bisa dicoba setelah `modprobe`.

## Daftar

`[pw]` = butuh password sudo, dilewati kalau jalan tanpa password.

Netfilter / nf_tables:

| Nama | CVE | Kernel | Syarat |
|---|---|---|---|
| nf_tables UAF (obj) | CVE-2023-32233 | 5.1 - 6.3.3 | nf_tables |
| nf_tables UAF (mqueue) | CVE-2022-32250 | 5.13 - 5.18.1 | nf_tables, gcc |
| nf_tables OOB | CVE-2022-1015 | 5.12 - 5.16 | nf_tables |
| nf_tables stack OOB | CVE-2023-0179 | 5.5 - 6.2 | nf_tables |
| nf_tables double-free | CVE-2024-1086 | 5.14 - 6.7 | nf_tables |
| nf_tables type confusion | CVE-2022-34918 | 5.18 - 5.19 | nf_tables |
| nft UAF2 | CVE-2022-2586 | 5.0 - 5.18 | - |
| netfilter OOB (32-bit) | CVE-2021-22555 | 2.6.19 - 5.11 | ip_tables |
| netfilter OOB | CVE-2021-22555 | 2.6.32 - 5.11 | - |
| nf_dup_netdev UAF | CVE-2022-25636 | 5.4 - 5.16.11 | nf_dup_netdev |
| fs_context heap overflow | CVE-2022-0185 | 5.1 - 5.16.1 | nf_tables |
| cls_route UAF | CVE-2022-2588 | 5.12 - 5.19 | cls_route |

Page cache, filesystem, fragmen:

| Nama | CVE | Kernel | Syarat |
|---|---|---|---|
| DirtyPipe | CVE-2022-0847 | 5.8 - 5.16.11 | - |
| Dirty Pedit | CVE-2026-46331 | 5.18 - 7.1-rc7 | - |
| PACKET_EDIT_MEME | CVE-2026-46331 | 5.18 - 7.1 | Ubuntu |
| DirtyFrag | CVE-2026-43284 | universal | - |
| Fragnesia | CVE-2026-46300 | universal | - |
| Fragnesia v2 | enhanced | universal | - |
| DirtyClone | CVE-2026-43503 | 7.1-rc1 - 7.1-rc4 | - |
| skb_shift | CVE-2026-43503 | 3.9 - 7.1-rc5 | - |
| GRO Flag Loss | CVE-2026-43503 | 3.9 - 7.1-rc5 | - |
| DirtyDecrypt | CVE-2026-31635 | 5.0 - 7.x | - |
| PinTheft | page-cache | 5.0 - 7.x | - |
| pidfd-race | CVE-2026-46333 | 5.0 - 7.x | - |
| CopyFail | CVE-2026-31431 | 5.0 - 7.x | - |
| IPv6 Frag Escape | 6.12.x escape | 6.12.0 - 6.12.999 | flag la57 |
| Bad Epoll | CVE-2026-46242 | 6.12.67 | kptr_restrict=0 |
| overlayfs SUID copy | CVE-2023-0386 | 5.11 - 6.2 | overlay |
| OverlayFS | CVE-2021-3493 | 3.0 - 5.11 | - |
| StackRot | CVE-2023-3269 | 6.1 - 6.4 | minimal 2 core |
| watch_queue OOB | CVE-2022-0995 | 5.8 - 5.16.16 | - |
| ZcopyReaper | CVE-2026-43502 | 4.17 - 7.1-rc3 | rds |

Userspace:

| Nama | CVE | Kernel | Syarat |
|---|---|---|---|
| Sudo chroot [pw] | CVE-2025-32463 | universal | sudo 1.9.14 - 1.9.18 |
| Baron Samedit | CVE-2021-3156 | universal | sudo < 1.9.5p2 |
| Looney Tunables | CVE-2023-4911 | universal | glibc 2.34 - 2.38 |
| Sudoedit EDITOR [pw] | CVE-2023-22809 | universal | sudo < 1.9.12p2 |
| Sudo pwfeedback [pw] | CVE-2019-18634 | universal | pwfeedback aktif |
| glibc OUTPUT_CHARSET [pw] | CVE-2026-136270 | universal | glibc <= 2.44, su setuid |
| PwnKit | CVE-2021-4034 | universal | pkexec setuid |
| Polkit D-Bus | CVE-2021-3560 | universal | dbus-send, polkitd |
| Pack2TheRoot | CVE-2026-41651 | universal | dbus-send |
| dirty_sock | CVE-2019-7304 | universal | socket snapd, python3 |

Container:

| Nama | CVE | Kernel | Syarat |
|---|---|---|---|
| Docker Socket | escape | universal | docker.sock writable |
| CIFSwitch | CVE-2026-46243 | 5.0 - 7.x | cifs.upcall |
| FUSE OOB | CVE-2026-31694 | 6.15 - 9.x | fusermount3 |

## Filter

`uname -r` diubah jadi angka, dibandingkan sama range tiap entri. Di luar range masuk daftar lewat, alasannya ditulis. Syarat dicek juga, yang gagal ditandai `[!]`.

Sukses dideteksi dari output (`uid=0(root)`, `euid=0`, `root shell`) dan exit code. `124`/`137` dihitung timeout.

## Build

```bash
./build.sh
```

Source masuk `.build/` (di-gitignore), binary ke `file/`, log di `.build/*.log`. Mau build ulang satu target: hapus foldernya di `.build/`, jalankan `./build.sh` lagi.

## Perhatian

- FUSE OOB nulis 24 byte ke page fisik sebelah. Bisa korup page cache atau panic. VM dulu.
- `overlayfs-static` dipakai dua CVE. Runner nampilin record pertama, jadi di kernel <= 5.11 label CVE-nya bisa salah, eksekusinya tetap benar.
- Beberapa exploit nulis ke `/etc/passwd` atau naruh file setuid. Snapshot VM.
- Gagal belum tentu kernelnya aman, bisa jadi PoC-nya yang rewel.
- `--force` buat kernel di luar range, risikonya panic.
