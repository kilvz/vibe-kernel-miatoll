Kernel LineageOS 22.2 (Android 15) untuk Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225 (sama seperti kernel stock LineageOS), CFI off (kompatibel APatch)..

Isi varian ini (v1.1, sudah termasuk v1.1-lto):
- APatch sudah dipatch ke kernel (kpimg-android 0.13.9, terbaru) — root tetap ada setelah flash, aplikasi APatch harus tetap terpasang. Tidak perlu patch ulang boot.img.
- TTL/HL target aktif (CONFIG_NETFILTER_XT_TARGET_HL) untuk fix TTL saat tethering: `iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64` (dan `ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64` untuk IPv6).
- File boot.img (boot-lto-root.img) di release ini: boot.img siap flash (stock boot.img + kernel ini), bisa dites dulu dengan `fastboot boot boot-lto-root.img` tanpa flash.

Catatan:
- Pre-patch APatch di varian ini pernah hang di logo Mi (2026-11-17) dan sempat dihapus; dikembalikan atas permintaan Kilv (2026-12-01). Tes dulu dengan `fastboot boot` sebelum flash permanen.

Cara flash (backup Boot dulu):
1. Backup partisi Boot di recovery.
2. Flash zip ini.
3. Reboot.
4. Kalau ada masalah, restore backup Boot dari recovery.
