Mengaktifkan Akar

Penggunaan permanen vs sementara

Ada beberapa kasus di mana Anda mungkin perlu menggunakan superuser, root, untuk waktu yang lama. Dalam kasus ini kita dapat dengan mudah mengakses akun root dengan sederhana sudo su(yang akan menanyakan kata sandi pengguna saat ini), memilih ikon terminal root di menu Kali, atau sebagai alternatif menggunakan su -(yang akan menanyakan kata sandi pengguna root) jika Anda telah menetapkan kata sandi untuk akun root yang Anda ketahui. Saat selesai, exitatau CTRL+D akan mengeluarkan kita dari cangkang yang ditinggikan ini.

Namun, mungkin ada saat-saat lain di mana Anda mungkin ingin menggunakan root di beberapa sesi tanpa perlu repot menaikkan hak istimewa. Dalam situasi ini kita perlu menginstal paket dan membuat beberapa modifikasi untuk sepenuhnya mengaktifkan akun root untuk digunakan karena alasan keamanan menjaga akun root tetap dinonaktifkan secara default.
Mengaktifkan akun root

Hal pertama yang harus dilakukan adalah menyetel kata sandi root, yang harus berbeda dengan kata sandi pengguna saat ini ( dalam hal ini kali). Kita dapat melakukan ini dengan melakukan hal berikut:

`kali@kali:~$ sudo passwd`
`[sudo] password for kali:`
`New password:`
`Retype new password:`
`passwd: password updated successfully`
`kali@kali:~$`

Harap perhatikan bahwa permintaan kata sandi tidak akan menampilkan keluaran saat Anda mengetikkan kata sandi, tetapi masih akan mencatat penekanan tombol.

Hal berikutnya yang perlu kita putuskan adalah apakah kita ingin menggunakan root melalui SSH atau melalui prompt login di lingkungan desktop mana pun yang diinstal.
Mengaktifkan root untuk SSH

Jika kita melihat /etc/ssh/sshd_configkita akan melihat garis PermitRootLogin . Kami ingin mengubah baris ini agar sesuai dengan kasus penggunaan kami:

`kali@kali:~$ grep PermitRootLogin /etc/ssh/sshd_config`
`#PermitRootLogin prohibit-password`
`# the setting of "PermitRootLogin without-password".`
`kali@kali:~$`
`kali@kali:~$ man sshd_config | grep -C 1 prohibit-password`
     `PermitRootLogin`
             `Specifies whether root can log in using ssh(1).  The argument must be yes, prohibit-password, forced-commands-only, or no.  The default`
             `is prohibit-password.`

             `If this option is set to prohibit-password (or its deprecated alias, without-password), password and keyboard-interactive authentication`
             `are disabled for root.`
`kali@kali:~$`
`kali@kali:~$ sudo systemctl restart ssh`
`kali@kali:~$`

Jika kami telah menyiapkan login berbasis kunci SSH untuk akun root, maka kami cukup menghapus komentar pada baris yang sesuai dan melanjutkan. Jika tidak, kita harus mengubah PermitRootLogin menjadi yes yang memungkinkan kita memasukkan kata sandi.
Mengaktifkan root untuk login GNOME dan KDE

Kami akan menginstal terlebih dahulu kali-root-loginuntuk mengubah banyak berkas konfigurasi yang akan mengizinkan kita untuk masuk ke akun root melalui GNOME GDM3 dan prompt masuk KDE. Langkah ini tidak diperlukan saat menggunakan lingkungan desktop lain:

`kali@kali:~$ sudo apt -y install kali-root-login`
`Reading package lists... Done`
`Building dependency tree`
`Reading state information... Done`
`The following NEW packages will be installed:`
  `kali-root-login`
`0 upgraded, 1 newly installed, 0 to remove and 1516 not upgraded.`
`Need to get 6,776 B of archives.`
`After this operation, 33.8 kB of additional disk space will be used.`
`Get:1 http://kali.download/kali kali-rolling/main amd64 kali-root-login all 2019.4.0 [6,776 B]`
`Fetched 6,776 B in 1s (10.9 kB/s)`
`Selecting previously unselected package kali-root-login.`
`(Reading database ... 333464 files and directories currently installed.)`
`Preparing to unpack .../kali-root-login_2019.4.0_all.deb ...`
`Adding 'diversion of /etc/gdm3/daemon.conf to /etc/gdm3/daemon.conf.original by kali-root-login'`
`Adding 'diversion of /etc/pam.d/gdm-password to /etc/pam.d/gdm-password.original by kali-root-login'`
`Adding 'diversion of /etc/pam.d/gdm-autologin to /etc/pam.d/gdm-autologin.original by kali-root-login'`
`Adding 'diversion of /etc/pam.d/lightdm-autologin to /etc/pam.d/lightdm-autologin.original by kali-root-login'`
`Adding 'diversion of /etc/pam.d/sddm to /etc/pam.d/sddm.original by kali-root-login'`
`Adding 'diversion of /etc/sddm.conf to /etc/sddm.conf.original by kali-root-login'`
`Unpacking kali-root-login (2019.4.0) ...`
`Setting up kali-root-login (2019.4.0) ...`
`Installing /usr/share/kali-root-login/daemon.conf as /etc/gdm3/daemon.conf`
`Installing /usr/share/kali-root-login/gdm-password as /etc/pam.d/gdm-password`
`Installing /usr/share/kali-root-login/gdm-autologin as /etc/pam.d/gdm-autologin`
`Installing /usr/share/kali-root-login/lightdm-autologin as /etc/pam.d/lightdm-autologin`
`Installing /usr/share/kali-root-login/sddm as /etc/pam.d/sddm`
`Installing /usr/share/kali-root-login/sddm.conf as /etc/sddm.conf`
`kali@kali:~$`

Kami sekarang dapat keluar dari akun pengguna non-root kami dan masuk ke root menggunakan kata sandi yang kami tetapkan sebelumnya. 