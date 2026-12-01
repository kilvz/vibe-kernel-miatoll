Kernel LineageOS 22.2 (Android 15) untuk Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225 (sama seperti kernel stock LineageOS), CFI off.

Isi varian ini (v1.1-lto-droidspaces-nopatch, sama seperti v1.1-lto-droidspaces KECUALI poin pertama):
- TANPA APatch pre-patch — kernel ini BERSIH, belum dipatch KernelPatch. Patch sendiri pakai aplikasi APatch (original atau versimu): pilih boot.img ini di APatch > "Select a boot image to patch", lalu flash hasilnya. CFI dan Shadow Call Stack sudah dimatikan supaya kernel ini tetap bisa dipatch APatch.
- TTL/HL target aktif (CONFIG_NETFILTER_XT_TARGET_HL) untuk fix TTL saat tethering: `iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64` (dan `ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64` untuk IPv6).
- DroidSpaces: opsi kernel untuk container (20/21 opsi utama aktif; hanya CFS_BANDWIDTH yang tidak ada karena SCHED_WALT — opsional, limit --cpus tidak tersedia; CGROUP_NS aktif via patch 03).
- File boot.img (boot-lto-droidspaces.img) di release ini: boot.img siap flash (stock boot.img + kernel ini), bisa dites dulu dengan `fastboot boot boot-lto-droidspaces.img` tanpa flash.

Catatan:
- Kalau kernel ini dipatch pakai APatch versimu (kpimg custom), hasilnya dipercaya APatch original DAN APatch versimu. Jangan install kernel hasil patch custom lewat APatch original — APatch original selalu patch ulang pakai kpimg stock dan itu menghapus kepercayaan ke APatch versimu. Install pertama via fastboot, selanjutnya bisa lewat fitur Install boot.img di APatch versimu.

Cara flash (backup Boot dulu):
1. Backup partisi Boot di recovery.
2. Flash zip ini ATAU flash boot.img via fastboot.
3. Reboot.
4. Kalau ada masalah, restore backup Boot dari recovery.

Cek DroidSpaces setelah flash: aplikasi DroidSpaces > Settings > Requirements > Check Requirements.
