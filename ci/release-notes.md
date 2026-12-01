Kernel LineageOS 22.2 (Android 15) untuk Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225 (sama seperti kernel stock LineageOS), CFI off..

Isi varian ini (v1.1, sudah termasuk v1.1-lto):
- APatch sudah dipatch ke kernel (kpimg-android 0.13.9) — root tetap ada setelah flash, aplikasi APatch harus tetap terpasang. Tidak perlu patch ulang boot.img.
- TTL/HL target aktif (CONFIG_NETFILTER_XT_TARGET_HL) untuk fix TTL saat tethering: `iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64` (dan `ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64` untuk IPv6).
- DroidSpaces: opsi kernel untuk container (20/21 opsi utama aktif; hanya CFS_BANDWIDTH yang tidak ada karena SCHED_WALT — opsional, limit --cpus tidak tersedia; CGROUP_NS aktif via patch 03).
- File boot.img (boot-lto-droidspaces.img) di release ini: boot.img siap flash (stock boot.img + kernel ini), bisa dites dulu dengan `fastboot boot boot-lto-droidspaces.img` tanpa flash.

Catatan:
- DroidSpaces + APatch sudah dikonfirmasi berfungsi di HP.

Cara flash (backup Boot dulu):
1. Backup partisi Boot di recovery.
2. Flash zip ini.
3. Reboot.
4. Kalau ada masalah, restore backup Boot dari recovery.

Cek DroidSpaces setelah flash: aplikasi DroidSpaces > Settings > Requirements > Check Requirements.
