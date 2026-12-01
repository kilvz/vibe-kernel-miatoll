Kernel LineageOS 22.2 (Android 15) untuk Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.0 r530567..

Isi varian ini (v1.1):
- APatch sudah dipatch ke kernel (kpimg-android 0.13.9, terbaru) — root tetap ada setelah flash, aplikasi APatch harus tetap terpasang. Tidak perlu patch ulang boot.img.
- TTL/HL target aktif (CONFIG_NETFILTER_XT_TARGET_HL) untuk fix TTL saat tethering: `iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64` (dan `ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64` untuk IPv6).
- File boot.img (boot-lto.img) di release ini: boot.img siap flash (stock boot.img + kernel ini), bisa dites dulu dengan `fastboot boot boot-lto.img` tanpa flash.

Catatan:
- CFI off (syarat APatch). Pre-patch APatch di varian ini belum dites di HP — pre-patch di varian root pernah hang di logo Mi (2026-11-17). Tes dulu dengan `fastboot boot` sebelum flash permanen.

Cara flash (backup Boot dulu):
1. Backup partisi Boot di recovery.
2. Flash zip ini.
3. Reboot.
4. Kalau ada masalah, restore backup Boot dari recovery.
