Mengonfigurasi Yubikeys untuk Otentikasi SSH

Dokumen ini menjelaskan cara mengonfigurasi Yubikey untuk autentikasi SSH
Prasyarat

Instal Alat Personalisasi Yubikey dan Daemon Kartu Cerdas

kali@kali:~$ sudo apt install -y yubikey-personalization scdaemon

Deteksi Yubikey

Pertama, Anda harus memastikan bahwa sistem Anda benar-benar mutakhir :

kali@kali:~$ pcsc_scan
Scanning present readers...
Reader 0: Yubico Yubikey 4 OTP+U2F+CCID 00 00
  Card state: Card inserted,
Possibly identified card (using /usr/share/pcsc/smartcard_list.txt):
    Yubico Yubikey 4 OTP+CCID

Konfigurasi<

Agar Yubikey kami terdeteksi sebagai kartu pintar, kami harus menyetel Yubikey kami ke mode CCID:

kali@kali:~$ sudo ykpersonalize -m 86
The USB mode will be set to: 0x86

Commit? (y/n) [n]: y

Setelah modifikasi ini, GPG seharusnya sekarang dapat mengenali Yubikey kita sebagai smart card:

kali@kali:~$ gpg --card-status
Reader ...........: Yubico Yubikey 4 OTP U2F CCID 00 00
Version ..........: 2.1
Manufacturer .....: Yubico
Key attributes ...: rsa2048 rsa2048 rsa2048
Max. PIN lengths .: 127 127 127
PIN retry counter : 3 0 3

Sekarang kita perlu mengubah PIN default yang dikonfigurasi.

PIN default adalah 123456 dan PIN admin default adalah 12345678.

kali@kali:~$ gpg --change-pin
gpg: OpenPGP card no. F8482212202010006041587850000 detected

1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 1 # Enter a new PIN
PIN changed.

1 - change PIN

Your selection? 3 # Enter a new admin PIN
PIN changed.

Your selection? q