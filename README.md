# Jarkom-Modul-5-2026-K-41

|         Nama         |     NRP     |
|----------------------|-------------|
|Aliya Rahmadina       | 5027251056  |
|Rayhan Fadhilah Allayn| 5027251126  |

## Pembagian

| Soal | Pemegang | Catatan |
|---|---|---|
| 1 | **Rayhan** | Hitung VLSM dan isi tabel/spreadsheet. **Aliya** memverifikasi hitungan, membuat gambar pohon IP, dan melingkari jalur Dummy-Plug ke Armisael. |
| 2, 3 | Berdua, **per cabang** | Rayhan: Gendou, Fuyutsuki, Maya, Toji, Shigeru, Makoto, Misato. Aliya: Hikari, Kaworu, Yui, Rei, Mari, Shinji, Asuka, Kensuke, Ritsuko, Kaji. Aliya juga memasang topologi dan menaikkan jumlah adapter di GNS3. |
| 4, 5 | **Rayhan** | Semuanya di Gendou (`gendo.sh`). |
| 6 | **Aliya** | IP statis semua node non-router, dibuat persisten. |
| 7 | **Rayhan** | MAGI. |
| 8 | **Aliya** | Listener Pen-Pen dan Tokyo3-Core. |
| 9 | **Aliya** | Sabotase di Shigeru. |
| 10 | **Aliya** | Sabotase di Misato dan Gendou. |
| 11, 12, 13 | **Rayhan** | Semuanya di MAGI (Casper dan Balthasar). |
| 14, 15, 16 | **Aliya** | Semuanya di Pen-Pen dan Tokyo3-Core. |
| 17, 18, 19 | **Rayhan** | Fuyutsuki, Shigeru, dan Zeruel (soal 19). |
| 20 | Berdua | Rayhan mengambil Gendou (router), Aliya dua node lain yaitu Pen-Pen dan Tokyo3-Core. |

## Laporan
[SPREADSHEET](VLSM_K41.xlsx) | [PROJECT GNS3](K-41-MODUL-5.gns3project)

SEELE berhasil menyusup ke jaringan NERV melalui Dummy System dan menempatkan Armisael sebagai pengkhianat di Switch-Monolith, bersebelahan dengan Zeruel yang masih setia. Jika Instrumentality dimulai, MAGI akan membuka seluruh data Geofront. Gendo hanya mengizinkan satu jalan keluar, yaitu NAT1, dan bersama 16 router di bawahnya (total 17 router) masing-masing menjaga satu LAN. Misinya adalah membangun Geofront, mengamankan MAGI, dan mengisolasi Armisael sebelum hitung mundur habis, tanpa ikut menyeret Zeruel. Jaringan dibangun pada prefix `10.84.0.0/21` dengan pembagian alamat VLSM, routing statis dari Gendou ke seluruh cabang, NAT lewat NAT1, dan pengamanan node dengan `iptables`. Pengerjaan memakai GNS3 dengan image ardhptr21/debinet (router, MAGI, Pen-Pen, Tokyo3-Core) dan ardhptr21/alpinet (node lainnya). 

## Soal 1
Markas sebesar ini dibangun tanpa peta alamat. Karena Gendo anti pemborosan, tiap subnet harus memakai prefix terkecil yang muat. Bagi prefix IP kelompok dengan VLSM untuk 17 LAN dan 16 link antar-router, diurutkan dari kebutuhan terbesar. Tampilkan tabel berisi network, prefix, gateway, broadcast, IP terpakai, dan sisa, lalu gambar pohon IP dengan subnet jalur Dummy-Plug ke Armisael dilingkari. Di laporan, jelaskan hitungan satu subnet.

### Ringkasan
*Prefix kelompok `10.84.0.0` dibagi menjadi 33 subnet (17 LAN dan 16 link router) di dalam `10.84.0.0/21`; alamat terpakai berakhir di `10.84.4.171`.*

### Langkah Pengerjaan
1. Menghitung kebutuhan IP tiap LAN: jumlah host ditambah satu alamat gateway (interface router). Link antar-router membutuhkan 2 IP.
2. Menentukan prefix terkecil yang muat: kebutuhan IP ditambah 2 (network dan broadcast) dibulatkan ke pangkat dua.
3. Mengurutkan blok dari yang terbesar ke terkecil; pada ukuran yang sama, LAN didahulukan dari link, lalu mengikuti urutan tabel. Dengan begitu tiap blok mulai di alamat yang habis dibagi ukurannya, sehingga tidak ada celah.
4. Mengalokasikan blok berurutan dari `10.84.0.0`; network ID blok berikutnya adalah broadcast blok sebelumnya ditambah 1.
5. Memverifikasi ulang seluruh baris tabel, lalu menggambar pohon pembagian dari `10.84.0.0/21` dan melingkari subnet pada jalur Dummy-Plug ke Armisael.

### Hasil Perhitungan
**Contoh Garden** (14 host): 14 host + 1 gateway = 15 IP terpakai. Ditambah network dan broadcast menjadi 17 alamat, sehingga `/28` (16 alamat) tidak muat dan dipakai `/27` (32 alamat, 30 usable). Sisa usable = 30 - 15 = 15 IP. Garden menempati `10.84.4.0/27` dengan gateway `10.84.4.1` dan broadcast `10.84.4.31`.
 
| No | Subnet | Jenis | Network | Gateway | Broadcast | IP Terpakai | Sisa |
|---|---|---|---|---|---|---|---|
| 1 | Quarters | LAN | 10.84.0.0/23 | 10.84.0.1 | 10.84.1.255 | 501 | 9 |
| 2 | Comm | LAN | 10.84.2.0/24 | 10.84.2.1 | 10.84.2.255 | 201 | 53 |
| 3 | Hangar | LAN | 10.84.3.0/25 | 10.84.3.1 | 10.84.3.127 | 101 | 25 |
| 4 | Bunker | LAN | 10.84.3.128/26 | 10.84.3.129 | 10.84.3.191 | 56 | 6 |
| 5 | Medic | LAN | 10.84.3.192/27 | 10.84.3.193 | 10.84.3.223 | 27 | 3 |
| 6 | Relay | LAN | 10.84.3.224/27 | 10.84.3.225 | 10.84.3.255 | 26 | 4 |
| 7 | Garden | LAN | 10.84.4.0/27 | 10.84.4.1 | 10.84.4.31 | 15 | 15 |
| 8 | Dock | LAN | 10.84.4.32/28 | 10.84.4.33 | 10.84.4.47 | 13 | 1 |
| 9 | Lab | LAN | 10.84.4.48/29 | 10.84.4.49 | 10.84.4.55 | 6 | 0 |
| 10 | Terminal | LAN | 10.84.4.56/29 | 10.84.4.57 | 10.84.4.63 | 4 | 2 |
| 11 | Cage | LAN | 10.84.4.64/29 | 10.84.4.65 | 10.84.4.71 | 4 | 2 |
| 12 | Dogma | LAN | 10.84.4.72/29 | 10.84.4.73 | 10.84.4.79 | 3 | 3 |
| 13 | Monolith | LAN | 10.84.4.80/29 | 10.84.4.81 | 10.84.4.87 | 3 | 3 |
| 14 | Radar | LAN | 10.84.4.88/29 | 10.84.4.89 | 10.84.4.95 | 5 | 1 |
| 15 | Archive | LAN | 10.84.4.96/30 | 10.84.4.97 | 10.84.4.99 | 2 | 0 |
| 16 | Intel | LAN | 10.84.4.100/30 | 10.84.4.101 | 10.84.4.103 | 2 | 0 |
| 17 | Cmd | LAN | 10.84.4.104/30 | 10.84.4.105 | 10.84.4.107 | 2 | 0 |
| 18 | Link Rei–Yui | LINK | 10.84.4.108/30 | 10.84.4.109 | 10.84.4.111 | 2 | 0 |
| 19 | Link Hikari–Gendou | LINK | 10.84.4.112/30 | 10.84.4.113 | 10.84.4.115 | 2 | 0 |
| 20 | Link Yui–Gendou | LINK | 10.84.4.116/30 | 10.84.4.117 | 10.84.4.119 | 2 | 0 |
| 21 | Link Kensuke–Asuka | LINK | 10.84.4.120/30 | 10.84.4.121 | 10.84.4.123 | 2 | 0 |
| 22 | Link Maya–Fuyutsuki | LINK | 10.84.4.124/30 | 10.84.4.125 | 10.84.4.127 | 2 | 0 |
| 23 | Link Kaworu–Hikari | LINK | 10.84.4.128/30 | 10.84.4.129 | 10.84.4.131 | 2 | 0 |
| 24 | Link Shinji–Yui | LINK | 10.84.4.132/30 | 10.84.4.133 | 10.84.4.135 | 2 | 0 |
| 25 | Link Mari–Yui | LINK | 10.84.4.136/30 | 10.84.4.137 | 10.84.4.139 | 2 | 0 |
| 26 | Link Ritsuko–Asuka | LINK | 10.84.4.140/30 | 10.84.4.141 | 10.84.4.143 | 2 | 0 |
| 27 | Link Fuyutsuki–Gendou | LINK | 10.84.4.144/30 | 10.84.4.145 | 10.84.4.147 | 2 | 0 |
| 28 | Link Misato–Gendou | LINK | 10.84.4.148/30 | 10.84.4.149 | 10.84.4.151 | 2 | 0 |
| 29 | Link Toji–Fuyutsuki | LINK | 10.84.4.152/30 | 10.84.4.153 | 10.84.4.155 | 2 | 0 |
| 30 | Link Shigeru–Gendou | LINK | 10.84.4.156/30 | 10.84.4.157 | 10.84.4.159 | 2 | 0 |
| 31 | Link Makoto–Shigeru | LINK | 10.84.4.160/30 | 10.84.4.161 | 10.84.4.163 | 2 | 0 |
| 32 | Link Asuka–Gendou | LINK | 10.84.4.164/30 | 10.84.4.165 | 10.84.4.167 | 2 | 0 |
| 33 | Link Kaji–Gendou | LINK | 10.84.4.168/30 | 10.84.4.169 | 10.84.4.171 | 2 | 0 |
 
![Pohon VLSM](assets/tree/tree_modul_5.png)
 
Pohon pembagian IP dari `10.84.0.0/21`. Lima subnet yang dilingkari adalah jalur Dummy-Plug ke Armisael: Lab `10.84.4.48/29`, Link Ritsuko-Asuka `10.84.4.140/30`, Link Asuka-Gendou `10.84.4.164/30`, Link Shigeru-Gendou `10.84.4.156/30`, dan Monolith `10.84.4.80/29`. Paket dari Dummy-Plug naik dulu ke Gendou, lalu turun ke Shigeru.

## Soal 2
Kabel sudah ditarik, tetapi Geofront tetap gelap karena belum ada alamat dan rute. Pasang semua node di GNS3 sesuai topologi, beri IP ke tiap interface router sesuai hasil soal 1, lalu aktifkan IP forwarding di semua router. Hanya Gendo yang terhubung ke NAT1 dan mendapat alamat lewat DHCP. Tunjukkan `ip -br` di tiap router dan ping dua ujung tiap link router ke router.
 
### Ringkasan
*Setiap router diberi alamat pada tiap interface dan `ip_forward` diaktifkan. Pada link `/30`, router yang lebih dekat ke Gendou memegang IP usable pertama; pada LAN, interface router memegang IP usable pertama (gateway). Bagian Aliya mencakup 10 router: Hikari, Kaworu, Yui, Rei, Mari, Shinji, Asuka, Kensuke, Ritsuko, dan Kaji.*

### Langkah Pengerjaan
1. Memasang topologi di GNS3 dan menaikkan jumlah adapter tiap router sesuai jumlah koneksinya (Gendou 9; Yui 5; Fuyutsuki, Asuka 4; Hikari, Shigeru 3; router lain 2).
2. Menarik kabel dengan `eth0` selalu mengarah ke atas (Gendou), lalu interface berikutnya ke bawah, dan mencatat pasangan interface tiap kabel.
3. Membuat script `/root/<nama>.sh` di tiap router yang mengaktifkan interface, memasang alamat, dan menyalakan `ip_forward`. Script juga memiliki mode `cek`.
4. Menjalankan script di semua router, lalu menjalankan `cek` untuk menampilkan `ip -br a` dan ping ke tetangga link dari masing-masing ujung.
![Topologi GNS3](assets/topologi/topologi.png)
 
 ### Command
**Hikari** — `scripts/soal2/hikari.sh` (script router lain ada di folder yang sama)
 
```
#!/bin/sh
# /root/hikari.sh  --  Router Hikari  (K-41, Operation Geofront)
# Skrip kumulatif: soal 2 sekarang, bagian soal 3 dst. ditambah di bawah.
# Pengkabelan GNS3 (adapter -> tujuan):
#   eth0: link ke Gendou
#   eth1: link ke Kaworu
#   eth2: Switch-Comm
 
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
 
if [ "$1" = cek ]; then   # sh /root/hikari.sh cek  -> ping ujung seberang tiap link
  echo "== link ke Gendou (10.84.4.113)"; ping -c 2 -W 1 10.84.4.113
  echo "== link ke Kaworu (10.84.4.130)"; ping -c 2 -W 1 10.84.4.130
  exit 0
fi
```

- `ip addr ... dev ethN`: memasang alamat link ke Gendou (`eth0`), link ke Kaworu (`eth1`), dan gateway LAN Switch-Comm (`eth2`).
- `ip link set ethN up`: mengaktifkan interface.
- `sysctl -w net.ipv4.ip_forward=1`: kernel meneruskan paket antar-interface sehingga node bertindak sebagai router.
- `sh /root/hikari.sh cek`: menampilkan `ip -br a` dan ping ke tetangga link.

**Verifikasi**
 
```
hostname
ip -br a
cat /proc/sys/net/ipv4/ip_forward
sh /root/<nama>.sh cek
```

Hasil: tiap router memiliki alamat pada semua interface, `ip_forward` bernilai `1`, dan ping ke tetangga link berhasil dari kedua ujung (0% packet loss).
 
![Hikari](assets/Soal2/soal2_hikari.png)
 
Hikari: hostname, `ip -br a`, `ip_forward`, dan hasil ping ke tetangga link.
![Kaworu](assets/Soal2/soal2_kaworu.png)
 
 ## Soal 3
Lampu mulai menyala, tetapi tiap segmen masih seperti pulau terpisah. Hubungkan semua subnet dengan routing statis dari Gendo ke bawah, cabang demi cabang, dengan jumlah rute sesedikit mungkin. Router selain Gendo cukup memiliki satu default route ke atas dan rute untuk subnet di bawahnya, sedangkan Gendo memakai default route ke NAT1. Subnet satu cabang yang bisa digabung tepat menjadi satu CIDR harus diringkas. Pada soal 3 sampai 5, node uji diberi IP dan gateway sementara. Buktikan Armisael bisa ping ke Lilith, Sachiel, dan Comm-Net.

### Ringkasan
*Tiap router selain Gendou diberi satu default route ke atas dan rute ke subnet di bawahnya; router ujung hanya memiliki default route. Di Gendou, rute ke setiap cabang diringkas bila bisa digabung tepat. Armisael, Lilith, Sachiel, dan Comm-Net diberi IP sementara untuk pengujian, dan Armisael berhasil ping ke Lilith, Sachiel, dan Comm-Net.*

### Langkah Pengerjaan
1. Menentukan subnet yang berada di bawah tiap router dari pohon IP, tanpa subnet link yang terhubung langsung ke router itu.
2. Membuat default route ke arah Gendou di tiap router selain Gendou, lalu menambahkan rute ke subnet di bawahnya dengan `ip route replace`.
3. Meringkas rute di Gendou: hanya Monolith `10.84.4.80/29` dan Radar `10.84.4.88/29` di balik Shigeru yang bisa digabung tepat menjadi `10.84.4.80/28` (dua blok `/29` berdampingan dan sejajar dengan batas `/28`). Cabang lain tidak memiliki blok yang bisa digabung tepat.
4. Memberi IP dan gateway sementara pada Armisael, Lilith, Sachiel, dan Comm-Net (permanen di soal 6).
5. Menguji ping dari Armisael ke Lilith, Sachiel, dan Comm-Net.

### Command
**Hikari** — `scripts/soal3/hikari.sh`
 
```
#!/bin/sh
# /root/hikari.sh  --  Router Hikari  (K-41, Operation Geofront)
# Skrip kumulatif: soal 2 sekarang, bagian soal 3 dst. ditambah di bawah.
# Pengkabelan GNS3 (adapter -> tujuan):
#   eth0: link ke Gendou
#   eth1: link ke Kaworu
#   eth2: Switch-Comm
 
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
 
if [ "$1" = cek ]; then hostname; ip -br a; ip route; exit 0; fi
 
### SOAL 3: routing statis (default ke atas + rute subnet di bawah, sudah diringkas)
ip route replace default via 10.84.4.113
ip route replace 10.84.3.224/27 via 10.84.4.130   # cabang Kaworu
ip route
### SOAL 4+: NAT/firewall (khusus Gendou)  (diisi nanti)
```
 
- `ip route replace default via 10.84.4.113`: default route ke Gendou, satu-satunya jalan ke atas.
- `ip route replace 10.84.3.224/27 via 10.84.4.130`: rute ke LAN Switch-Relay di balik Kaworu.
- `replace` dipakai agar script aman dijalankan berulang tanpa rute ganda.
**Armisael** (node uji, IP sementara) — `scripts/soal3/armisael.sh`
 
```
#!/bin/sh
# SOAL 3: IP SEMENTARA node uji Armisael (permanen di soal 6)
if [ "$1" = cek ]; then hostname; ip -br a; ip route; echo "== ping Lilith (10.84.4.74)"; ping -c 3 -W 1 10.84.4.74; echo "== ping Sachiel (10.84.3.130)"; ping -c 3 -W 1 10.84.3.130; echo "== ping Comm-Net (10.84.2.2)"; ping -c 3 -W 1 10.84.2.2; exit 0; fi
 
ip link set eth0 up
ip -4 addr flush dev eth0
ip addr add 10.84.4.83/29 dev eth0
ip route del default 2>/dev/null
ip route add default via 10.84.4.81
ip -br a
ip route
```
Node uji lain di bagian ini: `scripts/soal3/sachiel.sh` dan `scripts/soal3/commnet.sh`. Rute router bagian Aliya:
 
| Router | Default via | Rute tambahan |
|---|---|---|
| Hikari | `10.84.4.113` | `10.84.3.224/27` via `10.84.4.130` |
| Kaworu | `10.84.4.129` | - |
| Yui | `10.84.4.117` | `10.84.0.0/23` via `10.84.4.110`, `10.84.4.0/27` via `10.84.4.134`, `10.84.4.32/28` via `10.84.4.138` |
| Rei | `10.84.4.109` | - |
| Shinji | `10.84.4.133` | - |
| Mari | `10.84.4.137` | - |
| Asuka | `10.84.4.165` | `10.84.3.128/26` via `10.84.4.122`, `10.84.4.48/29` via `10.84.4.142` |
| Kensuke | `10.84.4.121` | - |
| Ritsuko | `10.84.4.141` | - |
| Kaji | `10.84.4.169` | - |

**Verifikasi**
 
```
# Armisael
sh /root/soal3_armisael.sh cek
```
 
Hasil: Armisael (`10.84.4.83`, gateway `10.84.4.81`) berhasil ping ke Lilith `10.84.4.74`, Sachiel `10.84.3.130`, dan Comm-Net `10.84.2.2` dengan 0% packet loss.
 
![Armisael](assets/Soal3/Armisael.png)

## Soal 4
Haus kabar dari dunia luar: Maya melapor bahwa semua sistem butuh update dari luar, padahal pintu keluarnya hanya Gendo. IP dari NAT1 juga bisa berganti kapan saja. Beri seluruh jaringan akses internet lewat Gendo. Konfigurasinya tidak boleh perlu diubah saat IP NAT1 berganti. Hanya traffic dari prefix internal yang keluar lewat NAT1 yang boleh diterjemahkan alamatnya, sedangkan traffic antar-LAN harus tetap membawa alamat asli pengirimnya. Node yang nanti memasang paket juga harus bisa me-resolve nama domain. Selesaikan sebelum node lain memasang paket. Buktikan ping 8.8.8.8 dan ping deb.debian.org dari Armisael dan Lilith berhasil, dan tunjukkan counter rule NAT.

### Ringkasan
*Gendou menerjemahkan alamat sumber lalu lintas internal yang keluar lewat NAT1 dengan `MASQUERADE` (`-s 10.84.0.0/16 ! -d 10.84.0.0/16 -o eth0`), sehingga tidak perlu diubah saat IP NAT1 berganti. Semua node diberi `nameserver 8.8.8.8` dan `8.8.4.4` agar bisa me-resolve nama domain. Armisael dan Lilith berhasil ping 8.8.8.8 dan `deb.debian.org`, dan counter rule NAT di Gendou naik (19 paket).*

### Langkah Pengerjaan
1. Memastikan Gendou sudah punya alamat dan default route dari DHCP NAT1 (`ip -br a show eth0`) dan bisa ping 8.8.8.8, karena instalasi paket di Gendou masih memakai jalur ini.
2. Menjalankan `soal4_gendou.sh` di Gendou: memasang `iptables` bila belum ada, memasang aturan `MASQUERADE` di `nat POSTROUTING` (dicek `-C` dulu), dan membiarkan DNS dari DHCP bila sudah ada.
3. Menjalankan `soal4_<nama>.sh` di tiap router lain (mengisi `/etc/resolv.conf`), dan `soal4_dns.sh` di node non-router.
4. Menguji dari Armisael dan Lilith (IP sementara dari soal 3): ping 8.8.8.8 dan `deb.debian.org`, lalu memeriksa counter di Gendou.

### Command
**Gendou** — `scripts/soal4/soal4_gendo.sh`

```
#!/bin/sh
# /root/soal4_gendo.sh  --  SOAL 4: NAT keluar lewat NAT1 (MASQUERADE) + DNS  (Router Gendou)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
WAN=eth0               # interface ke NAT1 (IP-nya dari DHCP, bisa berganti)
INT=10.84.0.0/16       # prefix internal kelompok

if [ "$1" = cek ]; then
  iptables -t nat -S POSTROUTING
  iptables -t nat -L POSTROUTING -n -v
  ip route show default
  cat /etc/resolv.conf
  exit 0
fi

# Gendou sudah punya internet lewat DHCP NAT1, jadi boleh memasang iptables sendiri
if ! command -v iptables >/dev/null 2>&1; then
  (apt-get update -qq && apt-get install -y -qq iptables) >/dev/null 2>&1 || apk add -q iptables >/dev/null 2>&1
fi
command -v iptables >/dev/null 2>&1 || { echo "iptables gagal dipasang"; exit 1; }
# beberapa container gagal memakai backend nft; pindah ke legacy bila perlu
iptables -t nat -S >/dev/null 2>&1 || update-alternatives --set iptables /usr/sbin/iptables-legacy >/dev/null 2>&1

# MASQUERADE (bukan SNAT --to-source): tidak perlu diubah saat IP NAT1 berganti.
# Hanya sumber internal yang keluar lewat NAT1 yang diterjemahkan; antar-LAN tidak tersentuh.
iptables -t nat -C POSTROUTING -s $INT ! -d $INT -o $WAN -j MASQUERADE 2>/dev/null || \
  iptables -t nat -A POSTROUTING -s $INT ! -d $INT -o $WAN -j MASQUERADE
iptables -t nat -L POSTROUTING -n -v

# DNS: biarkan yang dari DHCP bila sudah ada
grep -q '^nameserver' /etc/resolv.conf 2>/dev/null || printf 'nameserver 8.8.8.8\nnameserver 8.8.4.4\n' > /etc/resolv.conf
cat /etc/resolv.conf
```

**Router lain** (contoh Fuyutsuki) — `scripts/soal4/soal4_fuyutsuki.sh`; node non-router memakai `scripts/soal4/soal4_dns.sh` yang isinya sama.

```
#!/bin/sh
# /root/soal4_fuyutsuki.sh  --  SOAL 4: DNS agar node bisa me-resolve nama domain (Router Fuyutsuki)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }

if [ "$1" = cek ]; then cat /etc/resolv.conf; exit 0; fi

printf 'nameserver 8.8.8.8\nnameserver 8.8.4.4\n' > /etc/resolv.conf
cat /etc/resolv.conf
```

- `-t nat -A POSTROUTING`: alamat sumber diganti di akhir perjalanan paket, setelah rute dan interface keluar diketahui.
- `-s 10.84.0.0/16 ! -d 10.84.0.0/16`: hanya lalu lintas internal ke tujuan luar yang diterjemahkan; lalu lintas antar-LAN tetap membawa alamat asli pengirimnya.
- `-o eth0`: hanya yang keluar lewat sisi NAT1.
- `MASQUERADE` (bukan `SNAT --to-source`): memakai alamat `eth0` yang sedang aktif, jadi konfigurasi tidak perlu diubah saat IP NAT1 berganti.
- `iptables -t nat -C ... || -A ...`: aturan hanya ditambah bila belum ada.

**Verifikasi**

```
# Armisael dan Lilith
ping -c 3 8.8.8.8
ping -c 3 deb.debian.org

# Gendou
sh /root/soal4_gendou.sh cek
```

Hasil: ping 8.8.8.8 dan `deb.debian.org` dari Armisael dan Lilith berhasil (0% packet loss). Aturan `MASQUERADE` di Gendou menunjukkan **19 paket / 1384 byte**. Counter di tabel `nat` hanya menghitung paket pertama tiap koneksi baru, sehingga angkanya kecil. Alamat `eth0` Gendou sempat berganti dari `192.168.122.17` ke `192.168.122.16` dan NAT tetap bekerja tanpa mengubah konfigurasi, sesuai syarat soal.

![Gendou](assets/Soal4/Gendou.png)

Menjalankan `soal4_gendou.sh` di Gendou: aturan `MASQUERADE` terpasang dan DNS terisi.

![Hasil Gendou](assets/Soal4/Hasil_Gendou.png)

Mode `cek` di Gendou: counter `MASQUERADE` 19 paket / 1384 byte, default route, dan DNS dari DHCP NAT1.

![Hasil Armisael](assets/Soal4/Hasil%20Armisael.png)

Armisael: ping 8.8.8.8 dan `deb.debian.org` berhasil.

![Hasil Lilith](assets/Soal4/Hasil_Lilith.png)

Lilith: ping 8.8.8.8 dan `deb.debian.org` berhasil.

<details>
<summary>Konfigurasi DNS di router lain</summary>

![Asuka](assets/Soal4/Asuka.png)
![Fuyutsuki](assets/Soal4/Fuyutsuki.png)
![Hikari](assets/Soal4/Hikari.png)
![Kaji](assets/Soal4/Kaji.png)
![Kaworu](assets/Soal4/Kaworu.png)
![Kensuke](assets/Soal4/Kensuke.png)
![Makoto](assets/Soal4/Makoto.png)
![Mari](assets/Soal4/Mari.png)
![Maya](assets/Soal4/Maya.png)
![Misato](assets/Soal4/Misato.png)
![Rei](assets/Soal4/Rei.png)
![Ritsuko](assets/Soal4/Ritsuko.png)
![Shigeru](assets/Soal4/Shigeru.png)
![Shinji](assets/Soal4/Shinji.png)
![Toji](assets/Soal4/Toji.png)
![Yui](assets/Soal4/Yui.png)

</details>

## Soal 5
Pintu depan dikunci rapat: Kaji memperingatkan Kaworu bahwa SEELE cukup mengetuk pintu depan. Gendo mengunci NAT1: boleh keluar, tidak boleh dimasuki. Di Gendo, ubah policy INPUT dan FORWARD menjadi DROP. Lalu izinkan empat hal: (a) balasan koneksi yang sudah ada, (b) traffic dari jaringan internal ke internet, (c) traffic antar-LAN, dan (d) traffic dari jaringan internal ke Gendo sendiri. Loopback dan DHCP dari NAT1 juga harus tetap jalan. Koneksi baru dari sisi NAT1 tidak boleh masuk. Soal 2 sampai 4 harus tetap jalan, dan semuanya ditulis di gendo.sh. Tunjukkan iptables -S di Gendo, dan buktikan ping 8.8.8.8 dari Armisael masih berhasil.

### Ringkasan
*Policy `INPUT` dan `FORWARD` di Gendou diubah menjadi `DROP`, dengan pengecualian: (a) balasan koneksi yang sudah ada (`ESTABLISHED,RELATED`), (b) internal ke internet, (c) antar-LAN, dan (d) internal ke Gendou sendiri, ditambah loopback dan DHCP dari NAT1. Koneksi baru dari sisi NAT1 tidak cocok dengan aturan mana pun sehingga jatuh ke `DROP`. Ping 8.8.8.8 dari Armisael tetap berhasil.*

### Langkah Pengerjaan
1. Mengosongkan hanya chain `INPUT` dan `FORWARD` di tabel `filter` (tabel `nat` dari soal 4 tidak disentuh).
2. Memasang aturan `INPUT`: loopback, `ESTABLISHED,RELATED`, DHCP (`udp sport 67 dport 68` dari `eth0`), dan sumber internal yang bukan dari `eth0`.
3. Memasang aturan `FORWARD`: `ESTABLISHED,RELATED`, internal ke `eth0`, dan antar-LAN (bukan dari dan ke `eth0`).
4. Mengubah policy `INPUT` dan `FORWARD` menjadi `DROP` terakhir, setelah semua pengecualian terpasang.
5. Memeriksa `iptables -S` dan menguji ping 8.8.8.8 dari Armisael.

### Command
**Gendou** — `scripts/soal5/gendou.sh`

```
#!/bin/sh
# /root/soal5_gendou.sh  --  SOAL 5: kunci NAT1 (policy DROP + pengecualian)  (Router Gendou)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
WAN=eth0               # sisi NAT1
INT=10.84.0.0/16       # prefix internal kelompok

if [ "$1" = cek ]; then
  iptables -S
  iptables -L INPUT -n -v
  iptables -L FORWARD -n -v
  exit 0
fi

command -v iptables >/dev/null 2>&1 || { echo "iptables belum terpasang (jalankan soal 4)"; exit 1; }

# Kosongkan hanya chain INPUT dan FORWARD (tabel nat milik soal 4 tidak disentuh)
iptables -F INPUT
iptables -F FORWARD

# ---- INPUT (paket yang ditujukan ke Gendou sendiri)
iptables -A INPUT -i lo -j ACCEPT                                              # loopback
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT         # (a) balasan koneksi yang sudah ada
iptables -A INPUT -i $WAN -p udp --sport 67 --dport 68 -j ACCEPT               # DHCP dari NAT1
iptables -A INPUT ! -i $WAN -s $INT -j ACCEPT                                  # (d) internal -> Gendou

# ---- FORWARD (paket yang hanya lewat)
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT       # (a) balasan koneksi yang sudah ada
iptables -A FORWARD ! -i $WAN -s $INT -o $WAN -j ACCEPT                        # (b) internal -> internet
iptables -A FORWARD ! -i $WAN ! -o $WAN -s $INT -d $INT -j ACCEPT              # (c) antar-LAN

# Policy dipasang terakhir, setelah semua pengecualian siap
iptables -P INPUT DROP
iptables -P FORWARD DROP

iptables -S
```

- `! -i $WAN -s $INT`: sumber internal harus datang dari interface internal, sehingga paket dari NAT1 yang memalsukan alamat internal tetap ditolak.
- Aturan DHCP tetap ada supaya lease dari NAT1 bisa diperbarui.
- Policy `DROP` dipasang terakhir agar tidak terkunci di tengah konfigurasi.

**Verifikasi**

```
# Gendou
iptables -S

# Armisael
ping -c 3 8.8.8.8
```

Hasil: `-P INPUT DROP` dan `-P FORWARD DROP` aktif dan hanya ada aturan pengecualian di atas, tanpa aturan yang menerima koneksi baru dari `eth0`. Menjalankan ulang script tidak mengubah `iptables -S`. Ping 8.8.8.8 dari Armisael berhasil, dan aturan `MASQUERADE` soal 4 masih ada.

![Gendou](assets/Soal5/Gendou.png)

Menjalankan `soal5_gendou.sh`; `iptables -S` menampilkan policy `DROP` dan aturan pengecualian.

![Hasil Gendou](assets/Soal5/Hasil_Gendou.png)

`iptables -S` sebelum dan sesudah script dijalankan ulang tetap sama, dan aturan `MASQUERADE` soal 4 masih ada di `nat POSTROUTING`.

![Hasil Armisael](assets/Soal5/Hasil_Armisael.png)

Ping 8.8.8.8 dan `deb.debian.org` dari Armisael tetap berhasil setelah policy `DROP` aktif.

 ## Soal 6
Jaringan sudah hidup, tetapi para pilot dan staf tidak tahu alamat mereka sendiri; Unit-01 bahkan tidak tahu gateway-nya. Beri IP statis dan gateway ke semua node non-router sesuai aturan alamat di glosarium, dan simpan agar bertahan setelah restart. Tunjukkan `ip -br` dan ping ke gateway di Unit-01.

### Ringkasan
*Seluruh 25 node non-router diberi IP statis dan gateway. Alamat host diambil berurutan setelah gateway, mengikuti urutan nama pada switch di gambar (kiri ke kanan). Konfigurasi ditulis ke `/etc/network/interfaces` sehingga bertahan setelah node di-stop lalu di-start, dan script juga langsung menerapkan IP saat dijalankan.*

### Langkah Pengerjaan
1. Menentukan IP tiap node dari subnet LAN-nya: gateway adalah IP usable pertama, node mengikuti urutan pada switch.
2. Membuat script `/root/<nama>.sh` di tiap node. Script menulis `/etc/network/interfaces` (folder yang disimpan GNS3 di volume node) lalu menerapkan IP dan default route saat itu juga.
3. Menjalankan script di semua node dan memeriksa dengan `cek`.
4. Membuktikan persistensi: Unit-01 di-stop lalu di-start, kemudian IP muncul kembali tanpa menjalankan script.

### Command
**Unit-01** — `scripts/soal6/unit01.sh` (script node lain di folder yang sama)
 
```
#!/bin/sh
# SOAL 6: IP statis + gateway (Unit-01), PERMANEN
IP=10.84.4.66; PREFIX=29; MASK=255.255.255.248; GW=10.84.4.65
 
if [ "$1" = cek ]; then
  hostname; ip -br a; ip route
  echo "== ping gateway $GW"; ping -c 3 -W 1 $GW
  exit 0
fi
 
# 1) simpan permanen
cat > /etc/network/interfaces <<CONF
auto lo
iface lo inet loopback
 
auto eth0
iface eth0 inet static
    address $IP
    netmask $MASK
    gateway $GW
CONF
 
# 2) terapkan sekarang juga
ip link set eth0 up
ip -4 addr flush dev eth0
ip addr add $IP/$PREFIX dev eth0
ip route del default 2>/dev/null
ip route add default via $GW
ip -br a
ip route
```
 
- `cat > /etc/network/interfaces`: konfigurasi statis permanen yang dibaca GNS3 saat node menyala.
- `ip addr add $IP/$PREFIX dev eth0` dan `ip route add default via $GW`: menerapkan konfigurasi tanpa menunggu restart.
- `ip -4 addr flush dev eth0`: membersihkan alamat lama agar tidak ganda.
Alamat 25 node non-router:
 
| Node | Subnet | IP | Gateway |
|---|---|---|---|
| Quarters | Quarters | 10.84.0.2/23 | 10.84.0.1 |
| Comm-Net | Comm | 10.84.2.2/24 | 10.84.2.1 |
| Hangar-Crew | Hangar | 10.84.3.2/25 | 10.84.3.1 |
| Sachiel | Bunker | 10.84.3.130/26 | 10.84.3.129 |
| Pen-Pen | Medic | 10.84.3.194/27 | 10.84.3.193 |
| Medic-Bay | Medic | 10.84.3.195/27 | 10.84.3.193 |
| Relay-Node | Relay | 10.84.3.226/27 | 10.84.3.225 |
| Garden-Staff | Garden | 10.84.4.2/27 | 10.84.4.1 |
| Dock-Crew | Dock | 10.84.4.34/28 | 10.84.4.33 |
| Entry-Plug | Lab | 10.84.4.50/29 | 10.84.4.49 |
| Dummy-Plug | Lab | 10.84.4.51/29 | 10.84.4.49 |
| Magi-Casper | Terminal | 10.84.4.58/29 | 10.84.4.57 |
| Magi-Balthasar | Terminal | 10.84.4.59/29 | 10.84.4.57 |
| Magi-Melchior | Terminal | 10.84.4.60/29 | 10.84.4.57 |
| Unit-01 | Cage | 10.84.4.66/29 | 10.84.4.65 |
| Unit-02 | Cage | 10.84.4.67/29 | 10.84.4.65 |
| Unit-00 | Cage | 10.84.4.68/29 | 10.84.4.65 |
| Lilith | Dogma | 10.84.4.74/29 | 10.84.4.73 |
| Adam | Dogma | 10.84.4.75/29 | 10.84.4.73 |
| Zeruel | Monolith | 10.84.4.82/29 | 10.84.4.81 |
| Armisael | Monolith | 10.84.4.83/29 | 10.84.4.81 |
| Radar-Array | Radar | 10.84.4.90/29 | 10.84.4.89 |
| Archive-Vault | Archive | 10.84.4.98/30 | 10.84.4.97 |
| Spy | Intel | 10.84.4.102/30 | 10.84.4.101 |
| Tokyo3-Core | Cmd | 10.84.4.106/30 | 10.84.4.105 |
 
**Verifikasi** (Unit-01 setelah di-stop lalu di-start)
 
```
hostname
ip -br a
ping -c 3 10.84.4.65
```
 
Hasil: setelah restart, `eth0` Unit-01 kembali ber-IP `10.84.4.66/29` tanpa menjalankan script, dan ping ke gateway Misato `10.84.4.65` berhasil.
 
![Unit-01](assets/Soal6/Unit-01.png)

## Soal 7
Membangunkan MAGI: Casper, Balthasar, dan Melchior di Switch-Terminal menunggu diaktifkan. Ritsuko ingin ketiganya melayani dulu, urusan keamanan dibahas nanti. Pasang iptables dan netcat-traditional lewat /root/<nama>.sh, lalu nyalakan listener sesuai port di glosarium. Dari Lilith, kirim pesan ke ketiganya dan ke port 5001 Balthasar. Tampilkan pesan yang diterima di tiap node.

### Ringkasan
*Ketiga node MAGI memasang `iptables` dan `netcat-traditional` lewat script di `/root`, lalu menyalakan listener TCP: Casper 5000, Balthasar 5000 dan 5001, Melchior 5000. Lilith mengirim pesan ke keempat port itu, dan pesan muncul di log tiap node.*

### Langkah Pengerjaan
1. Memastikan tiap node MAGI punya IP dan gateway (soal 6), serta DNS (`soal4_dns.sh`), supaya bisa memasang paket lewat Gendou.
2. Menjalankan `soal7_<nama>.sh`: memasang `iptables` dan `netcat-traditional`, memilih `nc.traditional`, lalu menyalakan listener tiap port dalam loop (`nc -l -p`) yang menyimpan pesan di `/root/received_<port>.log`.
3. Memeriksa `readlink -f $(command -v nc)` di tiap node (`/usr/bin/nc.traditional`).
4. Dari Lilith mengirim pesan dengan `nc` ke Casper, Balthasar (5000 dan 5001), dan Melchior, lalu menampilkan lognya dengan mode `cek`.

### Command
**Magi-Casper** — `scripts/soal7/magicasper/soal7_magicasper.sh` (Balthasar dan Melchior identik; yang berbeda hanya `PORTS` dan alamat)

```
#!/bin/sh
# /root/soal7_magicasper.sh  --  SOAL 7: pasang iptables + netcat-traditional, nyalakan listener  (Magi-Casper, 10.84.4.58)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
PORTS="5000"          # port TCP listener sesuai glosarium soal

if [ "$1" = cek ]; then
  hostname; ip -br a
  echo "== listener"; ss -ltn 2>/dev/null | grep -E ":($(echo $PORTS | tr ' ' '|')) "
  for p in $PORTS; do echo "== pesan yang diterima di port $p"; cat /root/received_$p.log 2>/dev/null; done
  exit 0
fi

# 1) paket (butuh internet lewat Gendou dan DNS dari soal4_dns.sh)
if ! command -v apt-get >/dev/null 2>&1; then echo "apt-get tidak ada di node ini"; exit 1; fi
if ! command -v iptables >/dev/null 2>&1 || ! dpkg -s netcat-traditional >/dev/null 2>&1; then
  apt-get update -qq; apt-get install -y -qq iptables netcat-traditional || { echo "Instal paket gagal (cek DNS dan internet)"; exit 1; }
fi
# pastikan 'nc' memakai versi traditional
update-alternatives --set nc /bin/nc.traditional >/dev/null 2>&1

# 2) listener: tiap port diulang agar tetap menerima setelah satu koneksi selesai
for p in $PORTS; do
  if ss -ltn 2>/dev/null | grep -q ":$p "; then echo "listener $p sudah jalan"; continue; fi
  nohup sh -c "while true; do nc -l -p $p >> /root/received_$p.log 2>&1; done" >/dev/null 2>&1 &
  echo "listener TCP $p dinyalakan"
done
sleep 1
ss -ltn 2>/dev/null | grep -E ":($(echo $PORTS | tr ' ' '|')) "
```

Pembungkus tiap node (`scripts/soal7/<nama>/<nama>.sh`) menjalankan `soal6_<nama>.sh`, DNS, lalu script soal 7.

- `apt-get update -qq; apt-get install ...`: dipisah dengan `;` supaya kegagalan update salah satu repositori (misalnya peringatan tanda tangan karena selisih jam) tidak menghentikan instalasi.
- `update-alternatives --set nc /bin/nc.traditional`: sintaks `-l -p` yang dipakai listener berlaku untuk versi traditional.
- Loop `while true; do nc -l -p ...; done`: listener tetap menerima setelah satu koneksi selesai.

**Verifikasi**

```
# Lilith
echo "Halo Casper dari Lilith"          | nc -w 2 10.84.4.58 5000
echo "Halo Balthasar 5000 dari Lilith"  | nc -w 2 10.84.4.59 5000
echo "Halo Balthasar 5001 dari Lilith"  | nc -w 2 10.84.4.59 5001
echo "Halo Melchior dari Lilith"        | nc -w 2 10.84.4.60 5000

# Tiap node MAGI
sh /root/soal7_<nama>.sh cek
```

Hasil: Casper dan Melchior masing-masing menerima satu pesan di port 5000, dan Balthasar menerima satu pesan di port 5000 dan satu di port 5001.

![Magi-Casper](assets/Soal7/Magicasper.png)

Casper: paket terpasang dan listener 5000 menyala.

![Magi-Balthasar](assets/Soal7/Magibalthasar.png)

Balthasar: listener 5000 dan 5001 menyala.

![Magi-Melchior](assets/Soal7/Magimelchior.png)

Melchior: paket terpasang dan listener 5000 menyala.

![Lilith ke Casper](assets/Soal7/Lilith_Magicasper.png)

Lilith mengirim pesan ke Casper; pesan tampil di `received_5000.log` Casper.

![Lilith ke Balthasar](assets/Soal7/Lilith_Magibalthasar.sh.png)

Lilith mengirim pesan ke port 5000 dan 5001 Balthasar.

![Lilith ke Melchior](assets/Soal7/Lilith_Magimelchior.png)

Lilith mengirim pesan ke Melchior; pesan tampil di `received_5000.log`.
 
 ## Soal 8
Pen-Pen dan Tokyo3-Core sudah ditandai sebagai calon sasaran pertama SEELE. Sebelum dilindungi, keduanya harus melayani dulu agar kondisi normalnya diketahui: koneksi ke port 80 dijawab `Welcome to {hostname}`, dan koneksi ke port 8080 di Tokyo3-Core dijawab `syifa imutz`. Tunjukkan `nc` dari Lilith ke ketiga port itu, dan tunjukkan bahwa port yang tidak dilayani, misalnya 22, langsung gagal dan tidak menggantung.

### Ringkasan
*Pen-Pen melayani port 80, sedangkan Tokyo3-Core melayani port 80 dan 8080, dengan `nc` yang berjalan dalam loop di latar belakang. Dari Lilith, ketiga port dijawab sesuai ketentuan, sedangkan port 22 langsung ditolak (`exit=1`, durasi 0 detik).*

### Langkah Pengerjaan
1. Memastikan `nc` tersedia di Pen-Pen dan Tokyo3-Core (`which nc`); skrip memasang `netcat-traditional` bila belum ada.
2. Membuat script listener: `nc -l` di dalam loop `while true`, dijalankan dengan `nohup` di latar belakang. Opsi `-q 1` dipakai bila tersedia agar koneksi ditutup setelah pesan terkirim.
3. Menjalankan script di Pen-Pen dan Tokyo3-Core, lalu memeriksa proses `nc -l` dengan `cek`.
4. Menguji dari Lilith dengan `nc` ke port 80 dan 8080, serta ke port 22 yang tidak dilayani.

### Command
**Pen-Pen** — `scripts/soal8/penpen.sh`
 
```
#!/bin/sh
# SOAL 8: listener Pen-Pen (port 80)
if [ "$1" = cek ]; then hostname; ip -br a; ps aux | grep "nc -l" | grep -v grep; exit 0; fi
 
# pasang nc kalau belum ada 
command -v nc >/dev/null 2>&1 || { apt-get update && apt-get install -y netcat-traditional; }
Q=""; nc -h 2>&1 | grep -q -- "-q" && Q="-q 1"
 
pkill -f "nc -l -p" 2>/dev/null
nohup sh -c "while true; do echo \"Welcome to \$(hostname)\" | nc -l -p 80 $Q; done" >/dev/null 2>&1 &
sleep 1
ps aux | grep "nc -l" | grep -v grep
```
 
**Tokyo3-Core** — `scripts/soal8/tokyo3core.sh`
 
```
#!/bin/sh
# SOAL 8: listener Tokyo3-Core (port 80 dan 8080)
if [ "$1" = cek ]; then hostname; ip -br a; ps aux | grep "nc -l" | grep -v grep; exit 0; fi
 
# pasang nc kalau belum ada
command -v nc >/dev/null 2>&1 || { apt-get update && apt-get install -y netcat-traditional; }
Q=""; nc -h 2>&1 | grep -q -- "-q" && Q="-q 1"
 
pkill -f "nc -l -p" 2>/dev/null
nohup sh -c "while true; do echo \"Welcome to \$(hostname)\" | nc -l -p 80 $Q; done" >/dev/null 2>&1 &
nohup sh -c "while true; do echo \"syifa imutz\" | nc -l -p 8080 $Q; done" >/dev/null 2>&1 &
sleep 1
ps aux | grep "nc -l" | grep -v grep
```
 
- `nc -l -p 80 -q 1`: mendengarkan di port 80 dan menutup koneksi setelah pesan terkirim.
- `while true; do ... done`: listener dibuat ulang tiap koneksi selesai sehingga terus melayani.
- `nohup ... &`: listener tetap hidup di latar belakang walau console ditutup.
- Port 22 tidak dilayani, sehingga kernel langsung menjawab dengan penolakan.
**Verifikasi**
 
```
# Pen-Pen dan Tokyo3-Core
sh /root/soal8_<nama>.sh cek
 
# Lilith
echo | nc -w 3 10.84.3.194 80
echo | nc -w 3 10.84.4.106 80
echo | nc -w 3 10.84.4.106 8080
s=$(date +%s); echo | nc -w 5 10.84.3.194 22; echo "exit=$? durasi=$(( $(date +%s) - s ))s"
```
 
Hasil: proses `nc -l` berjalan di kedua node. Dari Lilith, port 80 menjawab `Welcome to Pen-Pen` dan `Welcome to Tokyo3-Core`, port 8080 menjawab `syifa imutz`, sedangkan port 22 menghasilkan `exit=1 durasi=0s`.
 
![Pen-Pen](assets/Soal8/Pen-pen.png)

Listener port 80 berjalan di Pen-Pen.
 
![Tokyo3-Core](assets/Soal8/Tokyo3-core.png)
 
Listener port 80 dan 8080 berjalan di Tokyo3-Core.
 
![Lilith](assets/Soal8/Lilith.png)
 
`nc` dari Lilith ke ketiga port berhasil, dan port 22 langsung ditolak.

## Soal 9
Tengah malam masuk laporan bahwa ada yang mengutak-atik jalur belakang di sekitar Shigeru. Lilith tidak mendapat jawaban dari Armisael, padahal Armisael masih bisa ping gateway-nya sendiri. Jalankan `break_routing.sh` di Shigeru tanpa membaca isinya, temukan semua penyebabnya, perbaiki, lalu buktikan Lilith bisa ping Armisael kembali.
 
### Ringkasan
*Script sabotase dijalankan di Shigeru tanpa dibaca, lalu penyebabnya dicari dari gejala. Ditemukan empat penyebab: `ip_forward` dimatikan, default route dibelokkan ke Makoto, subnet Dogma (tempat Lilith) di-blackhole, dan paket dari LAN dilempar ke tabel routing 100 yang berisi `unreachable default`. Setelah semuanya diperbaiki, Lilith bisa ping Armisael lagi.*

### Langkah Pengerjaan
1. Menjalankan `break_routing.sh` di Shigeru tanpa membaca isinya, lalu memastikan gejala: ping Lilith ke Armisael gagal, sedangkan Armisael masih bisa ping gateway `10.84.4.81`.
2. Mendiagnosis di Shigeru dengan `ip -br a`, `sysctl net.ipv4.ip_forward`, `ip route`, `ip rule`, dan `ip route show table 100`.
3. Memperbaiki keempat penyebab satu per satu.
4. Menguji ulang ping Lilith ke Armisael dan memeriksa kembali kondisi routing Shigeru.

### Command
**Shigeru** — `scripts/soal9/shigeru.sh`
 
```
#!/bin/sh
# SOAL 9: perbaiki sabotase routing di Shigeru
IF_UP=eth0; IF_LAN=eth1; GW_UP=10.84.4.157; DOGMA=10.84.4.72/29
 
if [ "$1" = cek ]; then
  hostname; ip -br a
  sysctl net.ipv4.ip_forward
  ip route; ip rule; ip route show table 100
  exit 0
fi
 
sysctl -w net.ipv4.ip_forward=1                              # 1) forwarding dimatikan
ip route replace default via $GW_UP dev $IF_UP               # 2) default route dibelokkan ke Makoto
ip route del blackhole $DOGMA 2>/dev/null                    # 3) subnet Dogma (Lilith) di-blackhole
ip rule del iif $IF_LAN lookup 100 priority 90 2>/dev/null   # 4) paket dari LAN dilempar ke tabel 100
ip route flush table 100 2>/dev/null                         #    tabel 100 berisi "unreachable default"
sh /root/soal9_shigeru_fix.sh cek 2>/dev/null || true
 ```
 
Empat penyebab dan perbaikannya:
 
| # | Penyebab | Bukti | Perbaikan |
|---|---|---|---|
| 1 | Forwarding dimatikan | `net.ipv4.ip_forward = 0` | `sysctl -w net.ipv4.ip_forward=1` |
| 2 | Default route dibelokkan ke Makoto | `default via 10.84.4.162 dev eth2` | `ip route replace default via 10.84.4.157 dev eth0` |
| 3 | Subnet Dogma (Lilith) di-blackhole | `blackhole 10.84.4.72/29` | `ip route del blackhole 10.84.4.72/29` |
| 4 | Paket dari LAN dilempar ke tabel 100 | `90: from all iif eth1 lookup 100` dan `unreachable default` | `ip rule del iif eth1 lookup 100 priority 90`, lalu `ip route flush table 100` |
 
Armisael masih bisa ping `10.84.4.81` karena itu alamat milik Shigeru sendiri, sehingga dijawab oleh tabel `local` (prioritas 0, dicek lebih dulu daripada rule sabotase di prioritas 90) tanpa perlu forwarding.
 
**Verifikasi**
 
```
# Shigeru
ip -br a
sysctl net.ipv4.ip_forward
ip route
ip rule
ip route show table 100
 
# Lilith
ping -c 3 10.84.4.83
 
# Armisael
ping -c 3 10.84.4.81
```
 
Hasil: sebelum perbaikan, ping Lilith ke Armisael gagal 100% sedangkan Armisael ke gateway berhasil; diagnosis menampilkan keempat penyebab. Setelah perbaikan, `ip_forward = 1`, default route kembali ke `10.84.4.157`, `blackhole` dan rule prioritas 90 hilang, tabel 100 kosong, dan ping Lilith ke Armisael berhasil.
 
![Lilith sebelum](assets/Soal9/Lilith_sebelum.png)
 
Gejala: ping Lilith ke Armisael gagal (100% packet loss).
 
![Armisael](assets/Soal9/Armisael.png)
 
Armisael tetap bisa ping gateway-nya `10.84.4.81`.
 
![Shigeru sebelum](assets/Soal9/Shigeru_sebelum.png)
 
Diagnosis di Shigeru: `ip_forward = 0`, default via Makoto, `blackhole 10.84.4.72/29`, rule prioritas 90, dan tabel 100 `unreachable default`.
 
![Shigeru sesudah](assets/Soal9/Shigeru_sesudah.png)
 
Kondisi Shigeru setelah perbaikan.
 
![Lilith sesudah](assets/Soal9/Lilith_sesudah.png)
 
Ping Lilith ke Armisael berhasil kembali (0% packet loss).

## Soal 10
Paginya giliran para pilot mengeluh: Unit-01, Unit-02, dan Unit-00 di Cage tidak bisa ping 8.8.8.8, padahal Spy di Intel baik-baik saja dan ping dari Cage ke Lilith normal. Jalankan `break_nat.sh` di Misato dan di Gendo (file yang sama, dijalankan di masing-masing node). Jelaskan kenapa Cage terdampak tetapi Intel tidak, buktikan Unit-01 bisa ping 8.8.8.8, dan sebutkan di router mana alamat sumber diterjemahkan.
 
### Ringkasan
*Dua aturan NAT perusak ditemukan, keduanya hanya mencocokkan subnet Cage `10.84.4.64/29`: `SNAT` ke `172.31.99.1` di Misato, dan `RETURN` di urutan pertama chain `POSTROUTING` di Gendou yang membuat paket Cage melewati `MASQUERADE`. Keduanya dihapus, dan alamat sumber sekarang hanya diterjemahkan di Gendou.*
 
### Langkah Pengerjaan
1. Memastikan kondisi normal, lalu menjalankan `break_nat.sh` di Misato dan Gendou tanpa membaca isinya.
2. Mengonfirmasi gejala: Unit-01 gagal ping 8.8.8.8, Spy tetap berhasil, dan Unit-01 ke Lilith tetap normal.
3. Memeriksa tabel `nat` di Misato dan Gendou dengan `iptables -t nat -L POSTROUTING -n -v --line-numbers`.
4. Menghapus aturan perusak di kedua node.
5. Menguji ulang ping Unit-01 ke 8.8.8.8 dan memeriksa counter `MASQUERADE` di Gendou.
### Command
**Misato** — `scripts/soal10/misato.sh`
 
```
#!/bin/sh
# SOAL 10: perbaiki sabotase NAT di Misato
if [ "$1" = cek ]; then iptables -t nat -L POSTROUTING -n -v --line-numbers; exit 0; fi
while iptables -t nat -D POSTROUTING -s 10.84.4.64/29 ! -d 10.84.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1 2>/dev/null; do :; done
iptables -t nat -L POSTROUTING -n -v --line-numbers
```
 
**Gendou** — `scripts/soal10/gendou.sh`
 
```
#!/bin/sh
# SOAL 10: perbaiki sabotase NAT di Gendou
if [ "$1" = cek ]; then iptables -t nat -L POSTROUTING -n -v --line-numbers; exit 0; fi
while iptables -t nat -D POSTROUTING -s 10.84.4.64/29 -o eth0 -j RETURN 2>/dev/null; do :; done
iptables -t nat -L POSTROUTING -n -v --line-numbers
```
 
- `-D POSTROUTING ...`: menghapus aturan perusak dengan parameter yang persis sama seperti saat dipasang.
- `while ...; do :; done`: terus menghapus sampai tidak ada lagi aturan yang cocok, sehingga tidak tersisa duplikat.
Kenapa gejalanya begitu: kedua aturan hanya mencocokkan sumber `10.84.4.64/29` (Cage). Spy berada di subnet lain sehingga lolos ke `MASQUERADE` seperti biasa. Ping Cage ke Lilith tidak terdampak karena aturan di Misato memakai `! -d 10.84.0.0/16`, sehingga hanya tujuan di luar jaringan internal yang diterjemahkan. Setelah diperbaiki, alamat sumber hanya diterjemahkan di **Gendou**, lewat `MASQUERADE` yang keluar ke NAT1 (`eth0`); Misato tidak menerjemahkan apa pun.
 
**Verifikasi**
 
```
# Misato dan Gendou
iptables -t nat -L POSTROUTING -n -v --line-numbers
iptables -t nat -S
 
# Unit-01
ping -c 3 8.8.8.8
ping -c 3 10.84.4.74
 
# Spy
ping -c 3 8.8.8.8
```
 
Hasil: sebelum perbaikan Unit-01 gagal ping 8.8.8.8 (100% loss) tetapi berhasil ping Lilith, Spy berhasil ping 8.8.8.8, Misato memiliki aturan `SNAT ... to:172.31.99.1`, dan Gendou memiliki `RETURN` di nomor 1. Setelah perbaikan, tabel `nat` Misato kosong (hanya policy), Gendou hanya memiliki `MASQUERADE`, Unit-01 berhasil ping 8.8.8.8, dan counter `MASQUERADE` bertambah.
 
![Unit-01 sebelum](assets/Soal10/Unit-01_sebelum_perbaikan.png)
 
Gejala di Unit-01: ping 8.8.8.8 gagal, ping ke Lilith berhasil.
 
![Spy sebelum](assets/Soal10/Spy_sebelum_perbaikan.png)
 
Spy tetap berhasil ping 8.8.8.8.
 
![Misato sebelum](assets/Soal10/Misato_sebelum_perbaikan.png)
 
Aturan perusak di Misato: `SNAT` sumber `10.84.4.64/29` ke `172.31.99.1`.
 
![Gendou sebelum](assets/Soal10/Gendou_sebelum_perbaikan.png)
 
Aturan perusak di Gendou: `RETURN` di nomor 1 sebelum `MASQUERADE`.
 
![Misato sesudah](assets/Soal10/Misato_setelah.png)
 
Aturan di Misato dihapus; tabel `nat` hanya berisi policy.
 
![Gendou sesudah](assets/Soal10/Gendou_setelah.png)
 
Aturan `RETURN` di Gendou dihapus; tersisa `MASQUERADE`.
 
![Counter MASQUERADE](assets/Soal10/Gendou_pingsetelah.png)
 
Counter `MASQUERADE` di Gendou bertambah setelah ping dari Unit-01.
 
![Unit-01 sesudah](assets/Soal10/Unit-01_setelah.png)
 
Unit-01 kembali berhasil ping 8.8.8.8.

## Soal 11
Casper harus jadi hantu: Casper adalah MAGI paling rahasia. Kalau SEELE tahu ia masih hidup, mereka tahu ke mana harus menyerang. Tidak ada perangkat lain yang boleh mem-ping Casper, termasuk yang satu switch. Casper sendiri tetap boleh mem-ping siapa saja. Layanan TCP 5000 Casper tetap hidup. Buktikan ping ke Casper dari Balthasar dan Lilith gagal, sedangkan ping dari Casper ke keduanya berhasil.

### Ringkasan
*Casper memasang satu aturan `INPUT` yang membuang (`DROP`) setiap `echo-request`, dari siapa pun termasuk Balthasar yang satu switch. Ping ke Casper dari Balthasar dan Lilith gagal (100% loss), sedangkan ping dari Casper ke keduanya berhasil dan TCP 5000 tetap hidup. Counter `DROP` menunjukkan 6 paket.*

### Langkah Pengerjaan
1. Memasang `iptables -I INPUT 1 -p icmp --icmp-type echo-request -j DROP` di Casper (dicek `-C` dulu supaya tidak dobel).
2. Menguji dari Balthasar dan Lilith: ping ke Casper.
3. Menguji dari Casper: ping ke Balthasar dan Lilith.
4. Memeriksa counter aturan dengan mode `cek`, lalu membuktikan TCP 5000 masih hidup dengan mengirim pesan `nc` dari Lilith.

### Command
**Magi-Casper** — `scripts/soal11/magicasper.sh`

```
#!/bin/sh
# /root/soal11_magicasper.sh  --  SOAL 11: Casper menjadi "hantu" (tidak boleh di-ping siapa pun)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }

if [ "$1" = cek ]; then
  hostname
  iptables -S INPUT
  iptables -L INPUT -n -v
  exit 0
fi

command -v iptables >/dev/null 2>&1 || { echo "iptables belum terpasang (jalankan soal 7)"; exit 1; }

# Buang (DROP) setiap echo-request yang masuk, dari siapa pun, termasuk satu switch.
# DROP, bukan REJECT: REJECT membalas dengan pesan error sehingga keberadaan Casper ketahuan.
# Hanya echo-request: echo-reply untuk ping yang dikirim Casper sendiri tetap diterima,
# dan TCP 5000 tidak tersentuh. Disisipkan di posisi 1 supaya selalu dievaluasi paling awal.
iptables -C INPUT -p icmp --icmp-type echo-request -j DROP 2>/dev/null || \
  iptables -I INPUT 1 -p icmp --icmp-type echo-request -j DROP

iptables -S INPUT
```

- `DROP`, bukan `REJECT`: `REJECT` membalas dengan pesan penolakan sehingga keberadaan Casper ketahuan; `DROP` hanya membuat ping timeout.
- Hanya `echo-request`: `echo-reply` untuk ping yang dikirim Casper sendiri tetap diterima, jadi Casper masih bisa mem-ping siapa saja.
- Dipasang di Casper sendiri (bukan di router), karena ping dari tetangga satu switch tidak melewati router.
- `-I INPUT 1`: aturan selalu diperiksa lebih dulu.

**Verifikasi**

```
# Balthasar dan Lilith
ping -c 3 -W 1 10.84.4.58

# Casper
ping -c 3 10.84.4.59
ping -c 3 10.84.4.74
sh /root/soal11_magicasper.sh cek
```

Hasil: ping dari Balthasar dan Lilith ke Casper 100% packet loss; ping dari Casper ke Balthasar dan Lilith berhasil (TTL 64 untuk satu switch dan TTL 62 untuk Lilith). Aturan `DROP icmptype 8` menunjukkan 6 paket / 504 byte, yaitu tiga ping dari masing-masing node.

![Casper](assets/Soal11/Magicasper-1.png)

Memasang aturan di Casper dan menguji ping dari Casper ke Balthasar dan Lilith.

![Counter Casper](assets/Soal11/Magicasper-2.png)

Mode `cek` di Casper: counter `DROP` untuk `echo-request`.

![Balthasar](assets/Soal11/magibalthasar.png)

Ping Balthasar ke Casper gagal (100% packet loss).

![Lilith](assets/Soal11/Lilith.png)

Ping Lilith ke Casper gagal (100% packet loss).

---

## Soal 12
Teknisi yang kelewat semangat: seorang teknisi menjalankan script hardening di Casper lalu pulang tanpa mengecek. Paginya Casper tidak bisa ping 8.8.8.8 dan tidak bisa apt-get update. Unit-00 juga tidak bisa menyambung ke TCP 5000 Casper. Ping ke Casper tetap ditolak, dan itu memang benar. Jalankan break_fw.sh di Magi-Casper, lalu perbaiki tanpa membatalkan tujuan hardening. Casper tetap menolak semua lalu lintas masuk yang tidak diizinkan, dan policy INPUT tetap DROP. Buktikan nc dari Unit-00 ke Casper port 5000 berhasil dan apt-get update di Casper berhasil.

### Ringkasan
*`break_fw.sh` di Casper menyisakan empat penyebab: `-P INPUT DROP` tanpa aturan `ESTABLISHED,RELATED`, semua ICMP masuk di-`DROP`, `OUTPUT` UDP 53 di-`DROP`, dan tidak ada aturan yang mengizinkan TCP 5000. Perbaikannya membangun ulang `INPUT` dan `OUTPUT` dengan policy `INPUT` tetap `DROP`, dan memasang kembali aturan ping dari soal 11. Casper kembali bisa ping 8.8.8.8 dan `apt-get update`, Unit-00 tersambung ke TCP 5000, dan Casper tetap menolak ping.*

### Langkah Pengerjaan
1. Mengambil kondisi normal: `iptables-save > /root/sebelum_soal12.rules`, ping 8.8.8.8, `apt-get update`, dan `nc` dari Unit-00 ke Casper port 5000.
2. Menjalankan `break_fw.sh` di Casper tanpa membaca isinya, lalu `iptables-save > /root/sesudah_rusak.rules` dan `iptables -S`.
3. Mengonfirmasi gejala: Casper tidak bisa ping 8.8.8.8 maupun Balthasar, `apt-get update` gagal (`Temporary failure resolving`), `nc` dari Unit-00 `exit=1`, dan ping ke Casper tetap ditolak.
4. Mencari penyebab dari `iptables -S`, lalu menulis `soal12_magicasper.sh` yang membangun ulang aturan.
5. Menjalankan perbaikan dan menguji ulang semua gejala.

### Penyebab dan gejala
| # | Penyebab di Casper | Gejala |
|---|---|---|
| 1 | `-A INPUT -p icmp -j DROP` membuang semua ICMP masuk, termasuk `echo-reply` | Ping keluar Casper gagal karena balasannya dibuang |
| 2 | `-A OUTPUT -p udp --dport 53 -j DROP` | `apt-get update` gagal karena nama domain tidak bisa di-resolve |
| 3 | `-P INPUT DROP` tanpa aturan `ESTABLISHED,RELATED` | Semua balasan untuk koneksi yang dimulai Casper dibuang |
| 4 | Tidak ada aturan yang mengizinkan TCP 5000 | `nc` dari Unit-00 gagal (`exit=1`), padahal listener masih hidup |

### Command
**Magi-Casper** — `scripts/soal12/magicasper.sh`

```
#!/bin/sh
# /root/soal12_magicasper.sh  --  SOAL 12: perbaikan hardening Casper (kumulatif, memuat juga soal 11)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }

if [ "$1" = cek ]; then
  hostname
  iptables -S
  iptables -L INPUT -n -v
  iptables -L OUTPUT -n -v
  exit 0
fi

command -v iptables >/dev/null 2>&1 || { echo "iptables belum terpasang (jalankan soal 7)"; exit 1; }

# Bangun ulang INPUT dan OUTPUT dari nol. Policy sementara ACCEPT agar tidak terkunci saat chain dikosongkan.
iptables -P INPUT ACCEPT
iptables -F INPUT
iptables -F OUTPUT

iptables -A INPUT -i lo -j ACCEPT                                          # loopback
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT     # balasan untuk koneksi/ping/DNS yang Casper mulai sendiri
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP                 # soal 11: tidak ada yang boleh mem-ping Casper
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT                            # layanan TCP 5000 tetap hidup

iptables -P INPUT DROP                                                     # tujuan hardening: semua masuk yang tidak diizinkan ditolak
iptables -P OUTPUT ACCEPT                                                  # Casper bebas keluar (DNS, apt, ping)

iptables -S
```

- `ESTABLISHED,RELATED` memulihkan balasan ping, DNS, dan TCP (penyebab 1 sampai 3).
- Aturan ICMP diganti dengan `echo-request` saja, sehingga Casper tetap menolak ping (soal 11) tetapi bisa menerima balasan.
- `OUTPUT` dikosongkan dari aturan DNS (penyebab 2) dengan policy `ACCEPT`.
- TCP 5000 diizinkan (penyebab 4) dan policy `INPUT` tetap `DROP`, sesuai tujuan hardening.

**Verifikasi**

```
# Casper
sh /root/soal12_magicasper.sh
iptables -S
ping -c 2 8.8.8.8
apt-get update 2>&1 | tail -3
ping -c 2 10.84.4.59

# Unit-00
nc -w 2 10.84.4.58 5000 < /dev/null; echo "exit=$?"

# Balthasar dan Lilith
ping -c 3 -W 1 10.84.4.58
```

Hasil: `iptables -S` menampilkan `-P INPUT DROP` dengan aturan loopback, `ESTABLISHED,RELATED`, `icmp-type 8 DROP`, dan `tcp dport 5000 ACCEPT`. Casper berhasil ping 8.8.8.8 dan Balthasar, `apt-get update` berhasil (semua `Hit`), `nc` dari Unit-00 `exit=0`, dan ping dari Balthasar dan Lilith ke Casper tetap 100% loss.

![break_fw.sh](assets/Soal12/Magicasper-1.png)

`break_fw.sh` dijalankan di Casper (`Script sudah dirusak`).

![Perbaikan Casper](assets/Soal12/Magicasper-2.png)

Setelah `soal12_magicasper.sh`: aturan baru, ping 8.8.8.8, `apt-get update`, dan ping ke Balthasar berhasil.

![Unit-00](assets/Soal12/Unit00.png)

`nc` dari Unit-00 ke Casper port 5000 berhasil (`exit=0`).

![Balthasar](assets/Soal12/Magibalthasar.png)

Ping dari Balthasar ke Casper tetap gagal.

![Lilith](assets/Soal12/Lilith.png)

Ping dari Lilith ke Casper tetap gagal.

---

## Soal 13
Brankas Balthasar: Balthasar menyimpan seluruh data Geofront, tapi terlalu banyak yang bisa mengetuk pintunya, termasuk tetangga satu switch. Hanya Casper dan semua Pilot yang boleh menyambung ke TCP 5000 dan 5001. Node lain, termasuk yang satu switch, harus langsung ditolak di kedua port itu, bukan dibiarkan menggantung sampai timeout. Lalu lintas lain tidak boleh terganggu. Balthasar tetap harus bisa ping 8.8.8.8 dan menerima balasannya. Buktikan nc ke port 5000 dan 5001: Unit-01 berhasil, Lilith dan Melchior ditolak seketika.

### Ringkasan
*Balthasar memakai chain `BRANKAS` yang hanya dipanggil untuk TCP 5000 dan 5001: lima `ACCEPT` untuk Casper dan semua Pilot (Unit-01, Unit-02, Unit-00, Sachiel), lalu `REJECT --reject-with tcp-reset` untuk sisanya. Unit-01 tersambung, sedangkan Lilith dan Melchior ditolak seketika (`exit=1`, di bawah 0,01 detik). Policy `INPUT` tetap `ACCEPT`, sehingga ping Balthasar ke 8.8.8.8 tidak terganggu.*

### Langkah Pengerjaan
1. Membuat chain `BRANKAS` berisi `ACCEPT` untuk `10.84.4.58`, `10.84.4.66`, `10.84.4.67`, `10.84.4.68`, dan `10.84.3.130`, lalu `REJECT` dengan `tcp-reset` sebagai aturan terakhir.
2. Memasang lompatan dari `INPUT` hanya untuk TCP port 5000 dan 5001 (`-m multiport`), dengan menghapus lompatan lama lebih dulu supaya tidak dobel.
3. Menguji `nc` ke port 5000 dan 5001 dari Unit-01, Lilith, dan Melchior dengan `time`.
4. Memeriksa counter `BRANKAS` dan ping 8.8.8.8 dari Balthasar.

### Command
**Magi-Balthasar** — `scripts/soal13/magibalthasar.sh`

```
#!/bin/sh
# /root/soal13_magibalthasar.sh  --  SOAL 13: brankas Balthasar (TCP 5000 dan 5001 hanya untuk Casper dan Pilot)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }

PORTS="5000,5001"
# Casper, lalu semua Pilot: Unit-01, Unit-02, Unit-00, Sachiel
ALLOWED="10.84.4.58 10.84.4.66 10.84.4.67 10.84.4.68 10.84.3.130"

if [ "$1" = cek ]; then
  hostname
  iptables -S INPUT
  iptables -L BRANKAS -n -v
  exit 0
fi

command -v iptables >/dev/null 2>&1 || { echo "iptables belum terpasang (jalankan soal 7)"; exit 1; }

# Chain sendiri supaya aturan rapi, counter terlihat, dan skrip aman dijalankan ulang.
iptables -N BRANKAS 2>/dev/null
iptables -F BRANKAS
for src in $ALLOWED; do
  iptables -A BRANKAS -s $src -j ACCEPT
done
# Sisanya (termasuk Melchior yang satu switch) ditolak seketika dengan TCP RST, bukan DROP:
# DROP membuat klien menunggu sampai timeout, REJECT membuatnya gagal langsung.
iptables -A BRANKAS -p tcp -j REJECT --reject-with tcp-reset   # -p tcp wajib untuk tcp-reset

# Hanya TCP 5000 dan 5001 yang dilewatkan ke chain ini; lalu lintas lain dan policy INPUT tidak disentuh.
# Hapus dulu semua lompatan lama (mencegah aturan dobel kalau skrip diulang), lalu pasang satu.
while iptables -D INPUT -p tcp -m multiport --dports $PORTS -j BRANKAS 2>/dev/null; do :; done
iptables -I INPUT 1 -p tcp -m multiport --dports $PORTS -j BRANKAS

iptables -S INPUT
iptables -S BRANKAS
```

- `REJECT --reject-with tcp-reset`: klien langsung gagal (`Connection refused`). `DROP` akan membuat klien menunggu sampai timeout, dan itu dilarang soal.
- `-p tcp` pada aturan `REJECT` wajib; tanpanya `iptables` menolak aturannya (`RULE_APPEND failed`) dan chain hanya berisi `ACCEPT`, sehingga semua node lolos.
- Policy `INPUT` tidak diubah, jadi lalu lintas selain TCP 5000 dan 5001 tidak terganggu.
- Chain `BRANKAS` dibuat sendiri supaya counter tiap sumber terlihat dan script aman dijalankan ulang.

**Verifikasi**

```
# Unit-01
nc -w 2 10.84.4.59 5000 < /dev/null; echo "exit=$?"
nc -w 2 10.84.4.59 5001 < /dev/null; echo "exit=$?"

# Lilith dan Melchior
time nc -w 5 10.84.4.59 5000 < /dev/null; echo "exit=$?"
time nc -w 5 10.84.4.59 5001 < /dev/null; echo "exit=$?"

# Balthasar
ping -c 2 8.8.8.8
sh /root/soal13_magibalthasar.sh cek
```

Hasil: Unit-01 `exit=0` di kedua port. Melchior mendapat `Connection refused` dengan waktu 0,003 detik dan `exit=1`, dan Lilith juga `exit=1` dalam 0,001 sampai 0,003 detik. Counter `BRANKAS`: `ACCEPT` Unit-01 8 paket / 432 byte dan `REJECT` 4 paket / 240 byte (empat SYN dari Lilith dan Melchior).

![Balthasar](assets/Soal13/Magibalthasar.png)

Memasang aturan, ping 8.8.8.8, dan counter `BRANKAS`.

![Unit-01](assets/Soal13/Unit-01.png)

Unit-01 tersambung ke port 5000 dan 5001 (`exit=0`).

![Melchior](assets/Soal13/Magimelchior.png)

Melchior ditolak seketika (`Connection refused`).

![Lilith](assets/Soal13/Lilith.png)

Lilith ditolak seketika (`exit=1`).

## Soal 14
Pen-Pen, pinguin Misato, hanya boleh dihubungi sesuai jadwal. Jadwal berlaku untuk ping dan TCP 80 ke Pen-Pen dari mana pun asalnya, dan jam komputer tidak boleh diubah. Pilot (Unit-01, Unit-02, Unit-00, Sachiel) boleh 08.00-16.00 WIB hanya Senin sampai Jumat; Staf Geofront (Lilith, Adam) boleh 17.00-23.00 WIB setiap hari; Terduga Dummy System (Entry-Plug, Dummy-Plug, Spy) selalu ditolak; lainnya bebas. Jadwal disimpan sebagai variabel di awal script Pen-Pen (`PILOT_START`, `PILOT_STOP`, `PILOT_DAYS`, `STAF_START`, `STAF_STOP`), diuji pada kondisi cocok dan tidak cocok. Tunjukkan hasil ping dari Unit-01, Lilith, dan Spy pada kedua kondisi.
 
### Ringkasan
*Aturan dibuat di chain `JADWAL` pada Pen-Pen yang hanya dipanggil dari `INPUT` untuk `echo-request` dan TCP 80. Jadwal ditulis dalam WIB lalu dikonversi ke UTC (WIB dikurangi 7 jam) karena modul `time` iptables membaca UTC. Di luar jadwal, pengirim ditolak dengan `REJECT`. Pada kondisi cocok Unit-01 dan Lilith diizinkan dan Spy ditolak; pada kondisi tidak cocok ketiganya ditolak.*
 
### Langkah Pengerjaan
1. Menetapkan alamat tiap kelompok: Pilot `10.84.4.66`, `.67`, `.68`, dan `10.84.3.130`; Staf `10.84.4.74` dan `.75`; Terduga `10.84.4.50`, `.51`, dan `10.84.4.102`.
2. Menulis jadwal sebagai variabel WIB di awal script (dapat diisi lewat environment untuk pengujian) dan fungsi `utc()` yang mengurangi 7 jam: 08.00-16.00 WIB menjadi 01:00-09:00 UTC, dan 17.00-23.00 WIB menjadi 10:00-16:00 UTC.
3. Menyusun chain `JADWAL`: terduga ditolak; pilot diterima hanya di jadwalnya (dengan hari kerja) dan ditolak di luarnya; staf diterima hanya di jadwalnya dan ditolak di luarnya; lainnya `RETURN` (bebas).
4. Memasang `jump` dari `INPUT` hanya untuk ping dan TCP 80, sekali saja.
5. Menguji kondisi cocok dan tidak cocok dengan mengganti variabel jadwal sesuai jam saat ini, lalu mengembalikan jadwal asli.
### Command
**Pen-Pen** — `scripts/soal14/penpen.sh`
 
```
#!/bin/sh
# SOAL 14: jadwal akses ke Pen-Pen (ping dan TCP 80)
 
PILOT_START=${PILOT_START:-08:00}
PILOT_STOP=${PILOT_STOP:-16:00}
PILOT_DAYS=${PILOT_DAYS:-Mon,Tue,Wed,Thu,Fri}
STAF_START=${STAF_START:-17:00}
STAF_STOP=${STAF_STOP:-23:00}
 
PILOT="10.84.4.66,10.84.4.67,10.84.4.68,10.84.3.130"   # Unit-01, Unit-02, Unit-00, Sachiel
STAF="10.84.4.74,10.84.4.75"                           # Lilith, Adam
DUMMY="10.84.4.50,10.84.4.51,10.84.4.102"              # Entry-Plug, Dummy-Plug, Spy
 
ipt(){ if [ "$DRYRUN" = 1 ]; then echo "iptables $*"; else iptables "$@"; fi; }
utc(){ h=${1%:*}; m=${1#*:}; h=${h#0}; h=${h:-0}; printf "%02d:%s" $(( (h + 17) % 24 )) "$m"; }
 
if [ "$1" = cek ]; then
  echo "UTC : $(date -u '+%a %H:%M')   WIB : $(date -u -d '+7 hours' '+%a %H:%M')"
  iptables -L JADWAL -n -v --line-numbers
  exit 0
fi
 
if [ "$DRYRUN" != 1 ]; then
  command -v iptables >/dev/null 2>&1 || apt-get install -y iptables >/dev/null 2>&1
  iptables -m time --help >/dev/null 2>&1 || { echo "modul time tidak tersedia"; exit 1; }
fi
 
PS=$(utc $PILOT_START); PE=$(utc $PILOT_STOP); SS=$(utc $STAF_START); SE=$(utc $STAF_STOP)
echo "Pilot : WIB $PILOT_START-$PILOT_STOP ($PILOT_DAYS)  =>  UTC $PS-$PE"
echo "Staf  : WIB $STAF_START-$STAF_STOP (tiap hari)      =>  UTC $SS-$SE"
 
deny(){ ipt -A JADWAL "$@" -p icmp -j REJECT --reject-with icmp-admin-prohibited
        ipt -A JADWAL "$@" -p tcp  -j REJECT --reject-with tcp-reset; }
 
ipt -N JADWAL 2>/dev/null
ipt -F JADWAL
deny -s $DUMMY                                                       # terduga: tidak pernah
ipt -A JADWAL -s $PILOT -m time --timestart $PS --timestop $PE --weekdays $PILOT_DAYS -j ACCEPT
deny -s $PILOT                                                       # pilot di luar jadwal
ipt -A JADWAL -s $STAF -m time --timestart $SS --timestop $SE -j ACCEPT
deny -s $STAF                                                        # staf di luar jadwal
ipt -A JADWAL -j RETURN                                              # lainnya: bebas
 
# pasang jump dari INPUT hanya untuk ping dan TCP 80 (sekali saja)
for r in "-p icmp --icmp-type echo-request" "-p tcp --dport 80"; do
  if [ "$DRYRUN" = 1 ]; then echo "iptables -I INPUT 1 $r -j JADWAL"
  else iptables -C INPUT $r -j JADWAL 2>/dev/null || iptables -I INPUT 1 $r -j JADWAL; fi
done
[ "$DRYRUN" = 1 ] || iptables -L JADWAL -n -v --line-numbers
```
 
- `utc()`: mengonversi jam WIB ke UTC dengan menambah 17 jam secara modulo 24 (setara dikurangi 7).
- `-m time --timestart ... --timestop ... --weekdays ...`: aturan hanya berlaku pada jam dan hari itu (dalam UTC).
- `deny()`: menolak ICMP dengan `icmp-admin-prohibited` dan TCP dengan `tcp-reset` agar pengirim langsung mendapat jawaban.
- `iptables -C INPUT ... || iptables -I INPUT 1 ...`: jump dipasang sekali saja sehingga aturan tidak ganda.
**Verifikasi**
 
```
# Pen-Pen: kondisi cocok (jadwal mencakup jam sekarang)
PILOT_START=12:00 PILOT_STOP=16:00 PILOT_DAYS=Mon,Tue,Wed,Thu,Fri,Sat,Sun STAF_START=12:00 STAF_STOP=16:00 sh /root/soal14_penpen.sh
 
# Pen-Pen: kondisi tidak cocok (jadwal jauh dari jam sekarang)
PILOT_START=03:00 PILOT_STOP=04:00 PILOT_DAYS=Mon,Tue,Wed,Thu,Fri,Sat,Sun STAF_START=03:00 STAF_STOP=04:00 sh /root/soal14_penpen.sh
 
# Unit-01, Lilith, dan Spy
ping -c 3 -W 2 10.84.3.194
echo | nc -w 3 10.84.3.194 80
echo "exit=$?"
```
 
Hasil: pada kondisi cocok, Unit-01 dan Lilith dibalas ping dan `nc` ke port 80 menjawab `Welcome to Pen-Pen` (`exit=0`), sedangkan Spy ditolak (`Packet filtered`, `exit=1`). Pada kondisi tidak cocok, ketiganya ditolak. Counter `ACCEPT` dan `REJECT` pada chain `JADWAL` bertambah sesuai pengujian.
 
![Jadwal asli](assets/Soal14/Pen-pen.png)
 
Jadwal asli aktif pada Pen-Pen (Kamis 14.40 WIB = 07:40 UTC): Pilot 01:00-09:00 UTC (Mon-Fri) dan Staf 10:00-16:00 UTC.
 
**Kondisi cocok**
 
![Pen-Pen cocok](assets/Soal14/Pen-pen_cocok.png)
 
Jadwal diatur cocok dengan jam sekarang, lalu `cek` memperlihatkan counter `ACCEPT` dan `REJECT` bertambah.
 
![Unit-01 cocok](assets/Soal14/Unit-01_cocok.png)
 
Unit-01 diizinkan.
 
![Lilith cocok](assets/Soal14/Lilith_cocok.png)
 
Lilith diizinkan.
 
![Spy cocok](assets/Soal14/Spy_cocok.png)
 
Spy tetap ditolak.
 
**Kondisi tidak cocok**
 
![Pen-Pen tidak cocok](assets/Soal14/Pen-pen_tidakcocok.png)
 
Jadwal digeser jauh dari jam sekarang.
 
![Unit-01 tidak cocok](assets/Soal14/Unit-01_tidakcocok.png)
 
Unit-01 ditolak.
 
![Lilith tidak cocok](assets/Soal14/Lilith_tidakcocok.png)
 
Lilith ditolak.
 
![Spy tidak cocok](assets/Soal14/Spy_tidakcocok.png)
 
Spy ditolak.
 
 ## Soal 15
Instrumentality makin dekat dan semua orang berebut mem-ping Tokyo3-Core. Batasi Tokyo3-Core agar hanya menjawab maksimal 5 ping per detik dan buang kelebihannya, tanpa mengganggu ping di bawah batas dan tanpa membatasi ping yang dikirim Tokyo3-Core sendiri. Pastikan rule benar-benar mengenai paket yang dituju dengan memeriksa urutan rule dan jenis paketnya. Buktikan ping rapat dari Lilith (misalnya `ping -i 0.1 -c 50`) sebagian hilang dan counter rule pembuangan naik, serta ping biasa dengan jeda minimal 3 detik semuanya berhasil.
 
### Ringkasan
*Chain `PINGLIMIT` di Tokyo3-Core hanya dipanggil untuk `echo-request` yang masuk: `ACCEPT` dengan `limit 5/second` (burst 5) diletakkan sebelum `DROP`. Ping rapat dari Lilith kehilangan 40% (30 dari 50 diterima), counter `ACCEPT` 30 dan `DROP` 20, ping biasa semuanya berhasil, dan ping keluar dari Tokyo3-Core tidak dibatasi.*
 
### Langkah Pengerjaan
1. Membuat chain `PINGLIMIT` berisi `ACCEPT` dengan `-m limit --limit 5/second --limit-burst 5`, lalu `DROP` sesudahnya.
2. Memasang `jump` dari `INPUT` hanya untuk `-p icmp --icmp-type echo-request`, sehingga `echo-reply` dan ping keluar tidak tersentuh.
3. Menguji ping rapat dari Lilith dengan `ping -i 0.1 -c 50 10.84.4.106` dan memeriksa counter chain.
4. Menguji ping biasa dengan jeda 3 detik, dan ping keluar dari Tokyo3-Core ke Lilith.
### Command
**Tokyo3-Core** — `scripts/soal15/tokyo3core.sh`
 
```
#!/bin/sh
# SOAL 15: batasi balasan ping Tokyo3-Core maks 5/detik
if [ "$1" = cek ]; then
  iptables -L PINGLIMIT -n -v --line-numbers
  iptables -L INPUT -n -v --line-numbers | head -5
  exit 0
fi
command -v iptables >/dev/null 2>&1 || apt-get install -y iptables >/dev/null 2>&1
iptables -N PINGLIMIT 2>/dev/null
iptables -F PINGLIMIT
# hanya paket echo-request yang MASUK (ping ke Tokyo3-Core); echo-reply dan ping keluar tidak tersentuh
iptables -A PINGLIMIT -m limit --limit 5/second --limit-burst 5 -j ACCEPT
iptables -A PINGLIMIT -j DROP
iptables -C INPUT -p icmp --icmp-type echo-request -j PINGLIMIT 2>/dev/null || \
  iptables -I INPUT 1 -p icmp --icmp-type echo-request -j PINGLIMIT
iptables -L PINGLIMIT -n -v --line-numbers
```
 
- `-m limit --limit 5/second --limit-burst 5`: menerima paling banyak 5 paket per detik dengan burst awal 5.
- Urutan: `ACCEPT` berbatas lebih dulu, `DROP` sesudahnya. Bila dibalik, semua ping langsung terbuang.
- `--icmp-type echo-request` pada `INPUT`: hanya ping masuk yang dibatasi; balasan yang diterima dan ping keluar tidak terkena.
**Verifikasi**
 
```
# Lilith
ping -i 0.1 -c 50 10.84.4.106
for i in 1 2 3 4 5; do ping -c 1 -W 2 10.84.4.106 | grep -E "bytes from|100%"; sleep 3; done
 
# Tokyo3-Core
sh /root/soal15_tokyo3core.sh cek
ping -i 0.1 -c 50 10.84.4.74
```
 
Hasil: ping rapat 50 paket diterima 30 (40% loss); counter `ACCEPT` 30 dan `DROP` 20 (total 50). Lima ping biasa semuanya berhasil. Ping rapat dari Tokyo3-Core ke Lilith diterima 50 dari 50 (0% loss).
 
![Ping rapat](assets/Soal15/Lilith.png)
 
Ping rapat dari Lilith: 50 dikirim, 30 diterima, 40% packet loss.
 
![Counter PINGLIMIT](assets/Soal14/Tokyo3-core.png)
 
Counter di Tokyo3-Core: `ACCEPT` 30 paket dan `DROP` 20 paket, sama dengan total ping rapat.
 
![Ping biasa](assets/Soal15/Lilith_ping.png)
 
Ping biasa dengan jeda 3 detik semuanya berhasil.
 
![Ping dari Tokyo3-Core](assets/Soal15/Tokyo3-core.png)
 
Ping keluar dari Tokyo3-Core ke Lilith tidak dibatasi (50 dikirim, 50 diterima, 0% loss).
 
## Soal 16
Dari Switch-Lab, Dummy-Plug mengetuk port sensitif Tokyo3-Core satu per satu seperti pencuri. Setiap koneksi TCP dari Dummy-Plug ke port 22, 23, dan 3306 di Tokyo3-Core harus dicatat di log dengan prefix `SCAN-NERV: ` lalu ditolak seketika, sedangkan port 80 dan 8080 tetap bisa diakses dan klien lain tidak terganggu. Buktikan `nc -w` dari Dummy-Plug ke port 22, 23, dan 3306 langsung ditolak, ke port 80 dan 8080 berhasil, dan tunjukkan counter rule pencatatan karena log kernel sering tidak terlihat di container.
 
### Ringkasan
*Chain `SCANNERV` di Tokyo3-Core hanya dipanggil untuk TCP dari Dummy-Plug (`10.84.4.51`) ke port 22, 23, dan 3306: aturan pertama `LOG` dengan prefix `SCAN-NERV: `, aturan kedua `REJECT --reject-with tcp-reset`. Ketiga port langsung ditolak dan counter `LOG` serta `REJECT` masing-masing naik 3, sedangkan port 80 dan 8080 tetap menjawab.*
 
### Langkah Pengerjaan
1. Membuat chain `SCANNERV` berisi `LOG` dengan `--log-prefix "SCAN-NERV: "`, lalu `REJECT` dengan `tcp-reset`.
2. Memasang `jump` dari `INPUT` hanya untuk sumber `10.84.4.51`, protokol TCP, port 22, 23, dan 3306 (`-m multiport --dports`).
3. Menguji dari Dummy-Plug dengan `nc -w 3` ke port 22, 23, 3306, 80, dan 8080 beserta waktu responsnya.
4. Memeriksa counter aturan `LOG` dan `REJECT` di Tokyo3-Core.
### Command
**Tokyo3-Core** — `scripts/soal16/tokyo3core.sh`
 
```
#!/bin/sh
# SOAL 16: catat dan tolak koneksi Dummy-Plug ke port sensitif
if [ "$1" = cek ]; then
  iptables -L SCANNERV -n -v --line-numbers
  iptables -L INPUT -n -v --line-numbers | head -6
  exit 0
fi
command -v iptables >/dev/null 2>&1 || apt-get install -y iptables >/dev/null 2>&1
iptables -N SCANNERV 2>/dev/null
iptables -F SCANNERV
iptables -A SCANNERV -j LOG --log-prefix "SCAN-NERV: " --log-level 4   # 1) catat (counter = jumlah percobaan)
iptables -A SCANNERV -p tcp -j REJECT --reject-with tcp-reset          # 2) tolak seketika
iptables -C INPUT -s 10.84.4.51 -p tcp -m multiport --dports 22,23,3306 -j SCANNERV 2>/dev/null || \
  iptables -I INPUT 1 -s 10.84.4.51 -p tcp -m multiport --dports 22,23,3306 -j SCANNERV
iptables -L SCANNERV -n -v --line-numbers
```
 
- `LOG` lebih dulu dari `REJECT`: bila penolakan lebih dulu, paket tidak sempat dicatat.
- `--reject-with tcp-reset`: koneksi ditolak seketika (bukan menggantung).
- `-m multiport --dports 22,23,3306`: satu aturan untuk ketiga port, dan hanya sumber Dummy-Plug yang terkena sehingga klien lain dan port 80 serta 8080 tidak terganggu.
- Counter aturan `LOG` dipakai sebagai bukti, karena log kernel sering tidak terlihat di container.
**Verifikasi**
 
```
# Dummy-Plug
for p in 22 23 3306 80 8080; do s=$(date +%s); echo | nc -w 3 10.84.4.106 $p; echo "port $p exit=$? durasi=$(( $(date +%s) - s ))s"; done
 
# Tokyo3-Core
sh /root/soal16_tokyo3core.sh cek
```
 
Hasil: port 22, 23, dan 3306 ditolak seketika (`exit=1`, `durasi=0s`), sedangkan port 80 menjawab `Welcome to Tokyo3-Core` dan port 8080 menjawab `syifa imutz` (`exit=0`). Counter `LOG` dan `REJECT` pada `SCANNERV` masing-masing 3.
 
![Dummy-Plug](assets/Soal16/Dummy-plug.png)
 
Uji dari Dummy-Plug ke lima port.
 
![Counter SCANNERV](assets/Soal16/Tokyo3-core.png)
 
Counter `LOG` dan `REJECT` masing-masing naik 3, sama dengan tiga percobaan ke port sensitif.

## Soal 17
Sihir hitam di jalur paket: Ritsuko meninggalkan memo di meja Gendo. Paket dari Casper ke Zeruel tidak pernah sampai ke Zeruel, karena ada router yang diam-diam mengalihkannya ke tempat lain. "Cari saja router yang menjadi gateway Switch-Terminal." Gendo menyuruhmu meniru router yang diam-diam itu untuk menjebak siapa pun. Di Fuyutsuki, alihkan setiap koneksi TCP dari Magi-Casper ke Zeruel supaya sampai di Pen-Pen. Casper tidak boleh sadar. Balasan yang ia terima harus tetap terlihat datang dari Zeruel. Ping tidak dialihkan. Nyalakan listener port 9000 di Pen-Pen dan Zeruel. Dari Casper, kirim pesan ke IP Zeruel port 9000. Buktikan pesan itu muncul di Pen-Pen, bukan di Zeruel. Tunjukkan juga tabel conntrack di Fuyutsuki.

### Ringkasan
*Di Fuyutsuki, `DNAT` di `nat PREROUTING` mengalihkan setiap koneksi TCP dari Magi-Casper (`10.84.4.58`) ke Zeruel (`10.84.4.82`) menjadi ke Pen-Pen (`10.84.3.194`). Pesan dari Casper ke port 9000 muncul di Pen-Pen, bukan di Zeruel. Balasannya tetap terlihat datang dari Zeruel karena conntrack di Fuyutsuki menulis balik alamat sumbernya. Ping tidak dialihkan.*

### Langkah Pengerjaan
1. Menyalakan listener TCP 9000 di Pen-Pen dan Zeruel (`soal17_penpen.sh` dan `soal17_zeruel.sh`).
2. Memasang aturan `DNAT` di Fuyutsuki dengan `soal17_fuyutsuki.sh` (memasang `conntrack` bila belum ada).
3. Dari Casper mengirim pesan ke IP Zeruel port 9000, dengan koneksi dijaga terbuka beberapa detik: `(echo "pesan jebakan dari Casper"; sleep 20) | nc -w 25 10.84.4.82 9000`.
4. Saat koneksi masih terbuka, menampilkan tabel conntrack di Fuyutsuki, lalu membandingkan log di Pen-Pen dan Zeruel.

### Command
**Fuyutsuki** — `scripts/soal17/fuyutsuki.sh`

```
#!/bin/sh
# /root/soal17_fuyutsuki.sh  --  SOAL 17: koneksi TCP Casper -> Zeruel dialihkan (DNAT) ke Pen-Pen  (Router Fuyutsuki)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
CASPER=10.84.4.58
ZERUEL=10.84.4.82
PENPEN=10.84.3.194

if [ "$1" = cek ]; then
  hostname
  iptables -t nat -S PREROUTING
  iptables -t nat -L PREROUTING -n -v
  echo "== tabel conntrack (TCP)"
  if command -v conntrack >/dev/null 2>&1; then conntrack -L -p tcp 2>/dev/null; else cat /proc/net/nf_conntrack 2>/dev/null; fi
  exit 0
fi

# paket yang dibutuhkan (internet lewat Gendou, DNS dari soal4)
need=""
command -v iptables  >/dev/null 2>&1 || need="$need iptables"
command -v conntrack >/dev/null 2>&1 || need="$need conntrack"
if [ -n "$need" ]; then
  apt-get update -qq; apt-get install -y -qq $need || echo "PERINGATAN: gagal memasang:$need"
fi
command -v iptables >/dev/null 2>&1 || { echo "iptables belum terpasang"; exit 1; }
iptables -t nat -S >/dev/null 2>&1 || update-alternatives --set iptables /usr/sbin/iptables-legacy >/dev/null 2>&1

# Hanya TCP dari Casper yang menuju Zeruel; ping (ICMP) dan sumber lain tidak tersentuh.
# DNAT di PREROUTING: tujuan diganti ke Pen-Pen. Balasan Pen-Pen lewat Fuyutsuki lagi, dan
# conntrack otomatis mengembalikan alamat sumbernya menjadi Zeruel, jadi Casper tidak curiga.
# Tanpa SNAT/MASQUERADE: Pen-Pen melihat sumber asli (Casper).
iptables -t nat -C PREROUTING -s $CASPER -d $ZERUEL -p tcp -j DNAT --to-destination $PENPEN 2>/dev/null || \
  iptables -t nat -I PREROUTING 1 -s $CASPER -d $ZERUEL -p tcp -j DNAT --to-destination $PENPEN

iptables -t nat -S PREROUTING
```

**Pen-Pen** — `scripts/soal17/penpen.sh` (Zeruel identik, `scripts/soal17/zeruel.sh`)

```
#!/bin/sh
# /root/soal17_penpen.sh  --  SOAL 17: listener TCP 9000 (Pen-Pen)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
PORT=9000
LOG=/root/received_$PORT.log

if [ "$1" = cek ]; then
  hostname
  ss -ltn 2>/dev/null | grep ":$PORT "
  echo "== pesan yang diterima di port $PORT"
  cat $LOG 2>/dev/null
  exit 0
fi

# butuh nc; pasang netcat-traditional bila belum ada (internet lewat Gendou, DNS dari soal4)
if ! command -v nc >/dev/null 2>&1; then
  command -v apt-get >/dev/null 2>&1 && { apt-get update -qq; apt-get install -y -qq netcat-traditional; }
fi
command -v nc >/dev/null 2>&1 || { echo "nc tidak tersedia di node ini"; exit 1; }

if ss -ltn 2>/dev/null | grep -q ":$PORT "; then echo "listener $PORT sudah jalan"; exit 0; fi
nohup sh -c "while true; do nc -l -p $PORT >> $LOG 2>&1; done" >/dev/null 2>&1 &
sleep 1
ss -ltn 2>/dev/null | grep ":$PORT "
```

- `PREROUTING`: tujuan harus diganti sebelum kernel memilih rute. Kalau diganti di `POSTROUTING`, rutenya sudah ke Zeruel.
- `-s Casper -d Zeruel -p tcp`: hanya TCP dari Casper yang dialihkan, jadi ping dan sumber lain tidak tersentuh.
- Tanpa `SNAT` atau `MASQUERADE`: Pen-Pen melihat sumber asli (Casper).
- Balasan Pen-Pen kembali lewat Maya ke Fuyutsuki, lalu conntrack mengembalikan alamat sumbernya menjadi Zeruel sebelum sampai ke Casper. Karena itu Casper tidak sadar.

**Verifikasi**

```
# Casper
(echo "pesan jebakan dari Casper"; sleep 20) | nc -w 25 10.84.4.82 9000

# Fuyutsuki (saat koneksi masih terbuka)
sh /root/soal17_fuyutsuki.sh cek

# Pen-Pen dan Zeruel
sh /root/soal17_<nama>.sh cek
```

Hasil: pesan `pesan jebakan dari Casper` muncul di log Pen-Pen, sedangkan log Zeruel kosong. Counter `DNAT` 1 paket / 60 byte. Tabel conntrack menampilkan satu entri `ESTABLISHED [ASSURED]`: arah asli `src=10.84.4.58 dst=10.84.4.82 dport=9000`, arah balasan `src=10.84.3.194 dst=10.84.4.58 sport=9000`.

![Fuyutsuki](assets/Soal17/Fuyutsuki.png)

Aturan `DNAT`, counter, dan tabel conntrack di Fuyutsuki.

![Pen-Pen](assets/Soal17/PenPen.png)

Pesan dari Casper diterima di Pen-Pen.

![Zeruel](assets/Soal17/Zeruel.png)

Log Zeruel kosong; pesan tidak sampai ke Zeruel.

---

## Soal 18
Gerbang Monolith dan Radar: Monolith dan Radar menyimpan rahasia terbesar NERV, dan Shigeru menjaganya tanpa kompromi. Pasang aturan di Shigeru. Node di dalam zona boleh memulai koneksi ke mana saja, dan balasannya tetap sampai. Node di luar zona tidak boleh memulai koneksi ke dalam zona. Satu pengecualian: ping dari subnet Terminal boleh masuk. Tolak berdasarkan arah datangnya, yaitu semua yang datang dari sisi Shigeru yang menghadap Gendo. Jangan menulis subnet luar satu per satu, supaya subnet baru langsung ikut terblokir. Buktikan ping Casper ke Zeruel berhasil, sedangkan ping Lilith ke Zeruel gagal.

### Ringkasan
*Shigeru memeriksa semua paket yang masuk lewat sisi Gendou (`eth0`) dengan chain `ZONA`: `ESTABLISHED,RELATED` diterima, `echo-request` dari subnet Terminal (`10.84.4.56/29`) diterima, dan sisanya di-`DROP`. Lalu lintas yang dimulai dari Monolith dan Radar tidak diperiksa. Ping Casper ke Zeruel berhasil, sedangkan ping Lilith ke Zeruel gagal.*

### Langkah Pengerjaan
1. Memastikan Shigeru bersih dari sabotase soal 9 (`ip_forward = 1`, tidak ada rute `blackhole`, tidak ada `ip rule`, dan tabel 100 kosong).
2. Mengambil bukti sebelum aturan: ping Casper dan Lilith ke Zeruel keduanya berhasil.
3. Menjalankan `soal18_shigeru.sh`: membuat chain `ZONA` dan menyisipkan lompatan `-I FORWARD 1 -i eth0 -j ZONA`.
4. Menguji ulang ping dari Casper dan Lilith ke Zeruel, lalu memeriksa counter `ZONA` dengan mode `cek`.

### Command
**Shigeru** — `scripts/soal18/Shigeru.sh`

```
#!/bin/sh
# /root/soal18_shigeru.sh  --  SOAL 18: gerbang zona sensitif Monolith dan Radar  (Router Shigeru)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
UP=eth0                      # sisi Shigeru yang menghadap Gendou (arah "luar")
TERMINAL=10.84.4.56/29       # subnet Switch-Terminal (pengecualian: boleh mem-ping zona)

if [ "$1" = cek ]; then
  hostname
  iptables -S FORWARD
  iptables -L ZONA -n -v
  exit 0
fi

# paket yang dibutuhkan (internet lewat Gendou, DNS dari soal4)
if ! command -v iptables >/dev/null 2>&1; then
  apt-get update -qq; apt-get install -y -qq iptables || { echo "iptables gagal dipasang"; exit 1; }
fi
iptables -t nat -S >/dev/null 2>&1 || update-alternatives --set iptables /usr/sbin/iptables-legacy >/dev/null 2>&1

# Chain sendiri (ZONA) supaya rapi, counter terlihat, dan aman dijalankan ulang.
iptables -N ZONA 2>/dev/null
iptables -F ZONA
iptables -A ZONA -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT                 # balasan untuk koneksi yang dimulai dari dalam zona
iptables -A ZONA -s $TERMINAL -p icmp --icmp-type echo-request -j ACCEPT              # satu-satunya pengecualian: ping dari Terminal
iptables -A ZONA -j DROP                                                              # koneksi baru dari luar ke dalam zona ditolak

# Semua yang MASUK lewat sisi Gendou diperiksa chain ZONA. Berdasarkan arah (interface), bukan daftar subnet,
# jadi subnet baru di luar zona otomatis ikut terblokir. Lalu lintas yang dimulai dari zona tidak diperiksa.
while iptables -D FORWARD -i $UP -j ZONA 2>/dev/null; do :; done
iptables -I FORWARD 1 -i $UP -j ZONA

iptables -S FORWARD
iptables -S ZONA
```

- Berdasarkan arah (`-i eth0`), bukan daftar subnet luar, sehingga subnet baru di luar zona otomatis ikut terblokir.
- `ESTABLISHED,RELATED`: balasan untuk koneksi yang dimulai dari dalam zona tetap sampai.
- Pengecualian hanya `echo-request` dari Terminal.
- `DROP` dipilih karena zona menyimpan rahasia terbesar: tanpa balasan, pemindai di luar tidak bisa membedakan alamat yang dijaga dari yang tidak ada. Soal hanya meminta "tolak" dan ping yang gagal; bila diperlukan penolakan seketika, ganti baris terakhir dengan `REJECT --reject-with icmp-admin-prohibited`.

**Verifikasi**

```
# Casper
ping -c 3 10.84.4.82

# Lilith
ping -c 3 -W 1 10.84.4.82

# Shigeru
sh /root/soal18_shigeru.sh cek
```

Hasil: Casper berhasil ping Zeruel (sebelum dan sesudah aturan), sedangkan Lilith berhasil sebelum aturan dan gagal (100% loss) sesudahnya. Counter `ZONA`: `ESTABLISHED,RELATED` 2 paket / 168 byte, `echo-request` dari Terminal 1 paket / 84 byte, dan `DROP` 3 paket / 252 byte. Conntrack menganggap `echo-request` berikutnya dengan ID yang sama sebagai koneksi yang sudah ada, sehingga hanya yang pertama kena aturan pengecualian.

![Shigeru](assets/Soal18/Shigeru.png)

Pemeriksaan Shigeru yang bersih dari sabotase soal 9, pemasangan aturan, dan counter `ZONA`.

![Casper sebelum](assets/Soal18/Magicasper_Sebelum.png)

Casper ke Zeruel sebelum aturan: berhasil.

![Casper sesudah](assets/Soal18/Magicasper_Sesudah.png)

Casper ke Zeruel sesudah aturan: tetap berhasil.

![Lilith sebelum](assets/Soal18/Lilith_Sebelum.png)

Lilith ke Zeruel sebelum aturan: berhasil.

![Lilith sesudah](assets/Soal18/Lilith_Sesudah.png)

Lilith ke Zeruel sesudah aturan: gagal (100% packet loss).

---

## Soal 19
Hukuman untuk sang pengkhianat: hitung mundur tinggal beberapa menit. Armisael tidak boleh lagi bicara dengan siapa pun, tapi Zeruel di sebelahnya tidak boleh ikut terhukum. Blokir semua lalu lintas masuk dan keluar Armisael, termasuk ke gateway dan tetangga satu switch. Isolasi tidak boleh dikerjakan di dalam Armisael, karena pengkhianat tidak bisa dipercaya. Untuk uji nc, nyalakan listener TCP 9000 di Armisael, Zeruel, dan Lilith. Ke Seele pakai TCP 53. Buktikan ping dan nc dari Armisael ke Seele, Zeruel, dan Lilith gagal. Buktikan ping dan nc dari Zeruel ke Seele dan Lilith berhasil.

### Ringkasan
*Armisael (`10.84.4.83`) diisolasi tanpa menyentuh Armisael sendiri. Karena Zeruel satu switch dengan Armisael, lalu lintas di antara keduanya tidak melewati Shigeru, sehingga aturan dipasang di dua tempat: di Shigeru (`FORWARD`, `INPUT`, dan `OUTPUT`) untuk gateway, Lilith, dan Seele, serta di Zeruel (`INPUT` dan `OUTPUT`) untuk tetangga satu switch. Ping dan `nc` dari Armisael ke Seele, Zeruel, dan Lilith gagal, ping Armisael ke gateway gagal, sedangkan ping dan `nc` dari Zeruel ke Seele dan Lilith berhasil.*

### Langkah Pengerjaan
1. Menyalakan listener TCP 9000 di Armisael, Zeruel, dan Lilith (`soal19_armisael.sh` dan `soal19_lilith.sh`, listener Zeruel dari soal 17). Ke Seele dipakai TCP 53.
2. Mengambil bukti sebelum isolasi dari Armisael: ping dan `nc` ke Seele, Zeruel, dan Lilith.
3. Menjalankan `soal19_shigeru.sh` di Shigeru dan `soal19_zeruel.sh` di Zeruel.
4. Mengambil bukti sesudah isolasi dari Armisael (semuanya gagal) dan dari Zeruel (semuanya berhasil), serta ping Armisael ke gateway `10.84.4.81`.
5. Memeriksa counter `DROP` di Shigeru dan Zeruel dengan mode `cek`.

### Command
**Shigeru** — `scripts/soal19/shigeru.sh`

```
#!/bin/sh
# /root/soal19_shigeru.sh  --  SOAL 19: isolasi Armisael dari sisi Shigeru  (Router Shigeru)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
ARM=10.84.4.83               # Armisael

if [ "$1" = cek ]; then
  hostname
  echo "== FORWARD";  iptables -L FORWARD -n -v
  echo "== INPUT";    iptables -L INPUT -n -v
  echo "== OUTPUT";   iptables -L OUTPUT -n -v
  exit 0
fi

if ! command -v iptables >/dev/null 2>&1; then
  apt-get update -qq; apt-get install -y -qq iptables || { echo "iptables gagal dipasang"; exit 1; }
fi
iptables -t nat -S >/dev/null 2>&1 || update-alternatives --set iptables /usr/sbin/iptables-legacy >/dev/null 2>&1

# Cek dulu (-C) baru sisipkan (-I): aman dijalankan ulang, dan selalu di atas aturan lain (termasuk ZONA soal 18).
add() { iptables -C "$@" 2>/dev/null || iptables -I "$@"; }
add FORWARD -s $ARM -j DROP     # Armisael -> Lilith, Seele, Radar, dst. (keluar)
add FORWARD -d $ARM -j DROP     # siapa pun -> Armisael (masuk)
add INPUT   -s $ARM -j DROP     # Armisael -> Shigeru sendiri (gateway-nya)
add OUTPUT  -d $ARM -j DROP     # Shigeru -> Armisael (balasan dan ping dari gateway)

iptables -S FORWARD
iptables -S INPUT
iptables -S OUTPUT
```

**Zeruel** — `scripts/soal19/zeruel.sh`

```
#!/bin/sh
# /root/soal19_zeruel.sh  --  SOAL 19: isolasi Armisael dari sisi tetangga satu switch  (Zeruel)
# Armisael dan Zeruel satu switch, jadi lalu lintas di antara keduanya tidak melewati Shigeru.
# Aturan dipasang di Zeruel (bukan di Armisael) dan hanya menyentuh alamat Armisael; Zeruel ke tujuan lain bebas.
[ "$(id -u)" = 0  ] || { echo "Harus root"; exit 1; }
ARM=10.84.4.83               # Armisael

if [ "$1" = cek ]; then
  hostname
  echo "== INPUT";  iptables -L INPUT -n -v
  echo "== OUTPUT"; iptables -L OUTPUT -n -v
  exit 0
fi

if ! command -v iptables >/dev/null 2>&1; then
  apt-get update -qq; apt-get install -y -qq iptables || { echo "iptables gagal dipasang"; exit 1; }
fi
iptables -t nat -S >/dev/null 2>&1 || update-alternatives --set iptables /usr/sbin/iptables-legacy >/dev/null 2>&1

add() { iptables -C "$@" 2>/dev/null || iptables -I "$@"; }
add INPUT  -s $ARM -j DROP      # Armisael -> Zeruel (termasuk ping dan nc)
add OUTPUT -d $ARM -j DROP      # Zeruel -> Armisael (termasuk balasan)

iptables -S INPUT
iptables -S OUTPUT
```

**Armisael** — `scripts/soal19/armisael.sh` (Lilith identik, `scripts/soal19/lilith.sh`): listener TCP 9000.

```
#!/bin/sh
# /root/soal19_armisael.sh  --  SOAL 19: listener TCP 9000 untuk uji nc (Armisael)
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
PORT=9000
LOG=/root/received_$PORT.log

if [ "$1" = cek ]; then
  hostname
  ss -ltn 2>/dev/null | grep ":$PORT "
  echo "== pesan yang diterima di port $PORT"
  cat $LOG 2>/dev/null
  exit 0
fi

command -v nc >/dev/null 2>&1 || { echo "nc tidak tersedia di node ini"; exit 1; }
if command -v ss >/dev/null 2>&1 && ss -ltn 2>/dev/null | grep -q ":$PORT "; then echo "listener $PORT sudah jalan"; exit 0; fi
nohup sh -c "while true; do nc -l -p $PORT >> $LOG 2>&1; done" >/dev/null 2>&1 &
sleep 1
ss -ltn 2>/dev/null | grep ":$PORT " || echo "listener TCP $PORT dinyalakan"
```

- `FORWARD -s/-d 10.84.4.83 DROP`: Armisael ke Lilith, Seele, dan Radar, serta sebaliknya.
- `INPUT -s` dan `OUTPUT -d` di Shigeru: Armisael ke gateway-nya sendiri.
- Aturan di Zeruel hanya mencocokkan alamat Armisael, jadi Zeruel ke tujuan lain tidak terhukum.
- Isolasi dikerjakan di Shigeru dan Zeruel, bukan di dalam Armisael.
- Aturan memakai alamat IP Armisael, sesuai soal.

**Verifikasi**

```
# Armisael (sesudah isolasi, semuanya gagal)
ping -c 3 -W 1 8.8.8.8
ping -c 3 -W 1 10.84.4.82
ping -c 3 -W 1 10.84.4.74
ping -c 3 -W 1 10.84.4.81
nc -w 2 8.8.8.8 53 < /dev/null; echo "exit=$?"
nc -w 2 10.84.4.82 9000 < /dev/null; echo "exit=$?"
nc -w 2 10.84.4.74 9000 < /dev/null; echo "exit=$?"

# Zeruel (semuanya berhasil)
ping -c 3 8.8.8.8
ping -c 3 10.84.4.74
nc -w 2 8.8.8.8 53 < /dev/null; echo "exit=$?"
nc -w 2 10.84.4.74 9000 < /dev/null; echo "exit=$?"

# Counter
sh /root/soal19_shigeru.sh cek
sh /root/soal19_zeruel.sh cek
```

Hasil: dari Armisael semua ping `100% packet loss` dan semua `nc` `exit=1`; dari Zeruel ping 8.8.8.8 dan Lilith berhasil serta `nc` `exit=0`. Pasangan bersih Armisael ke Zeruel: sebelum aturan di Zeruel, ping berhasil dan `nc` `exit=0`; sesudahnya ping 100% loss dan `nc` `exit=1`. Counter Shigeru: `FORWARD -s ... DROP` 10 paket / 744 byte dan `INPUT -s ... DROP` 3 paket / 252 byte (ping Armisael ke gateway). Counter Zeruel: `INPUT -s ... DROP` 5 paket / 372 byte.

Catatan: pada pengambilan awal, ping Armisael ke Zeruel sudah gagal sebelum aturan dipasang (`Destination Host Unreachable`) karena Zeruel gagal mengirim ARP. Penyebabnya ada pada node Zeruel, bukan pada aturan, dan pulih setelah node di-restart lalu script soal 4, 6, 17, dan 19 dijalankan ulang. Pembanding yang valid ada pada gambar `Armisael.png`.

![Armisael sebelum](assets/Soal19/Armisael_Sebelum.png)

Armisael sebelum isolasi: ping dan `nc` ke Seele dan Lilith berhasil; ping ke Zeruel gagal karena masalah ARP di Zeruel (lihat catatan).

![Armisael sesudah](assets/Soal19/Armisael_Sesudah.png)

Armisael sesudah isolasi: ping dan `nc` ke Seele, Zeruel, dan Lilith gagal.

![Armisael ke Zeruel dan gateway](assets/Soal19/Armisael.png)

Pasangan bersih Armisael ke Zeruel (sebelum berhasil, sesudah gagal) dan ping Armisael ke gateway `10.84.4.81` yang gagal.

![Shigeru](assets/Soal19/Shigeru.png)

Memasang aturan di Shigeru dan counter awal.

![Shigeru counter](assets/Soal19/Shigeru-2.png)

Counter Shigeru setelah pengujian: `INPUT -s 10.84.4.83 DROP` 3 paket (ping ke gateway).

![Zeruel](assets/Soal19/Zeruel.png)

Zeruel dipulihkan, aturan isolasi dipasang, dan Zeruel ke Seele dan Lilith berhasil (ping dan `nc`); aturan dilepas lalu dipasang lagi untuk pembanding Armisael.

![Zeruel counter](assets/Soal19/Zeruel-2.png)

Counter `DROP` di Zeruel untuk alamat Armisael (5 paket / 372 byte).
 
## Soal 20
NERV harus bisa dibangun ulang dengan cepat. Pilih tiga node, minimal satu router. Di tiap node, simpan rule dengan `iptables-save` ke `/root/<nama>.rules`, hapus semua rule iptables termasuk tabel nat serta rute yang ditambahkan sendiri, lalu pulihkan rule dengan `iptables-restore` dan rute dengan `/root/<nama>.sh`. Lakukan pemulihan dua kali berturut-turut; hasilnya harus sama, rule dan rute tidak dobel, dan node berfungsi seperti semula. Buktikan jumlah baris `iptables -S` dan `iptables -t nat -S` sama setelah pemulihan pertama dan kedua, dan buktikan node berfungsi lagi.
 
### Ringkasan
*Pada Pen-Pen dan Tokyo3-Core (bagian Aliya; Gendou dikerjakan Rayhan), aturan disimpan, seluruh aturan dan rute default dihapus, lalu dipulihkan dua kali dengan `iptables-restore` dan `/root/<nama>.sh`. Jumlah baris `iptables -S` dan `iptables -t nat -S` sama setelah pemulihan pertama dan kedua, dan rute default tetap satu baris.*
 
### Langkah Pengerjaan
1. Menyimpan aturan dengan `iptables-save > /root/<nama>.rules`.
2. Menghapus seluruh aturan tabel `filter`, `nat`, dan `mangle`, mengembalikan policy ke `ACCEPT`, dan menghapus rute default.
3. Memulihkan aturan dengan `iptables-restore` (mengganti seluruh aturan sekaligus sehingga tidak ada yang ganda) dan rute dengan `/root/<nama>.sh` (`ip route replace`).
4. Mengulang pemulihan satu kali lagi, lalu membandingkan hasil `hitung` pada tiap tahap.
5. Membuktikan node berfungsi lagi dengan menjalankan ulang pengujian aturannya.
### Command
**Pen-Pen** — `scripts/soal20/penpen.sh` (pembungkus uji dengan mode `simpan`, `hapus`, `pulih`, dan `hitung`)
 
```
#!/bin/sh
# SOAL 20: uji kebakaran (Pen-Pen). Pakai: simpan | hapus | pulih | hitung
NAMA=penpen
case "$1" in
  simpan)
    iptables-save > /root/$NAMA.rules
    echo "tersimpan: /root/$NAMA.rules ($(wc -l < /root/$NAMA.rules) baris)" ;;
  hapus)
    iptables -F; iptables -X
    iptables -t nat -F; iptables -t nat -X
    iptables -t mangle -F 2>/dev/null; iptables -t mangle -X 2>/dev/null
    iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
    ip route del default 2>/dev/null
    echo "semua aturan iptables (termasuk nat) dan rute dihapus" ;;
  pulih)
    iptables-restore < /root/$NAMA.rules && sh /root/$NAMA.sh
    echo "pemulihan selesai" ;;
  hitung)
    echo "iptables -S        : $(iptables -S | wc -l) baris"
    echo "iptables -t nat -S : $(iptables -t nat -S | wc -l) baris"
    echo "rute default       : $(ip route | grep -c '^default') baris"
    ip route ;;
  *) echo "pakai: sh $0 simpan|hapus|pulih|hitung" ;;
esac
```
 
**Tokyo3-Core** — `scripts/soal20/tokyo3core.sh` (identik, hanya `NAMA=tokyo3core`)
 
```
#!/bin/sh
# SOAL 20: uji kebakaran (Tokyo3-Core). Pakai: simpan | hapus | pulih | hitung
NAMA=tokyo3core
case "$1" in
  simpan)
    iptables-save > /root/$NAMA.rules
    echo "tersimpan: /root/$NAMA.rules ($(wc -l < /root/$NAMA.rules) baris)" ;;
  hapus)
    iptables -F; iptables -X
    iptables -t nat -F; iptables -t nat -X
    iptables -t mangle -F 2>/dev/null; iptables -t mangle -X 2>/dev/null
    iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
    ip route del default 2>/dev/null
    echo "semua aturan iptables (termasuk nat) dan rute dihapus" ;;
  pulih)
    iptables-restore < /root/$NAMA.rules && sh /root/$NAMA.sh
    echo "pemulihan selesai" ;;
  hitung)
    echo "iptables -S        : $(iptables -S | wc -l) baris"
    echo "iptables -t nat -S : $(iptables -t nat -S | wc -l) baris"
    echo "rute default       : $(ip route | grep -c '^default') baris"
    ip route ;;
  *) echo "pakai: sh $0 simpan|hapus|pulih|hitung" ;;
esac
```
 
File pemulih rute di tiap node (dipanggil oleh mode `pulih`):
 
```
# /root/penpen.sh
ip route replace default via 10.84.3.193 dev eth0
 
# /root/tokyo3core.sh
ip route replace default via 10.84.4.105 dev eth0
```
 
- `iptables-save`: menyimpan seluruh aturan ke file `.rules`.
- `-F` dan `-X` pada tabel `filter` dan `nat`: mengosongkan aturan dan chain buatan.
- `iptables-restore`: mengganti seluruh aturan dengan isi file, sehingga pemulihan berulang tidak menghasilkan aturan ganda.
- `ip route replace`: rute dipasang ulang tanpa duplikat.
**Verifikasi**
 
```
sh /root/soal20_<nama>.sh hitung   # sebelum
sh /root/soal20_<nama>.sh simpan
sh /root/soal20_<nama>.sh hapus
sh /root/soal20_<nama>.sh hitung   # setelah hapus
sh /root/soal20_<nama>.sh pulih
sh /root/soal20_<nama>.sh hitung   # pemulihan 1
sh /root/soal20_<nama>.sh pulih
sh /root/soal20_<nama>.sh hitung   # pemulihan 2
```
 
Hasil `hitung` (baris `iptables -S` / `iptables -t nat -S` / rute default):
 
| Node | Sebelum | Setelah hapus | Pemulihan 1 | Pemulihan 2 |
|---|---|---|---|---|
| Pen-Pen | 31 / 4 / 1 | 3 / 4 / 0 | 31 / 4 / 1 | 31 / 4 / 1 |
| Tokyo3-Core | 11 / 4 / 1 | 3 / 4 / 0 | 11 / 4 / 1 | 11 / 4 / 1 |
 
Angka sama pada pemulihan pertama dan kedua, dan rute default tetap satu baris.
 
![Pen-Pen](assets/Soal20/Pen-pen.png)
 
Uji kebakaran pada Pen-Pen: `hitung` sebelum, setelah hapus, dan setelah dua kali pemulihan.
 
![Tokyo3-Core](assets/Soal20/Tokyo3core.png)
 
Uji kebakaran pada Tokyo3-Core dengan hasil yang sama pada kedua pemulihan.
 
![Bukti Tokyo3-Core](assets/Soal20/Tokyo3core_bukti.png)
 
Tokyo3-Core berfungsi lagi: counter `PINGLIMIT` dan `SCANNERV` naik, `hitung` kembali `11 / 4 / 1`, dan ping ke 8.8.8.8 berhasil.
 
![Lilith](assets/Soal20/Lilith.png)
 
Ping rapat dari Lilith ke Tokyo3-Core kembali kehilangan 40% setelah pemulihan.
 
![Dummy-Plug](assets/Soal20/Dummyplug.png)
 
Port 22 dari Dummy-Plug ke Tokyo3-Core kembali ditolak seketika setelah pemulihan.

## Soal 20 (Gendou)
Uji kebakaran Geofront: NERV harus bisa dibangun ulang dengan cepat. Pilih tiga node sendiri, minimal satu router. Di tiap node, simpan dulu rule dengan iptables-save ke /root/<nama>.rules. Lalu hapus semua rule iptables termasuk tabel nat, dan hapus rute yang kamu tambahkan sendiri. Pulihkan rule dengan iptables-restore, dan pulihkan rute dengan /root/<nama>.sh. Lakukan pemulihan itu dua kali berturut-turut. Hasilnya harus sama: rule dan rute tidak dobel, dan node berfungsi seperti semula. Buktikan jumlah baris iptables -S dan iptables -t nat -S sama setelah pemulihan pertama dan kedua. Buktikan juga node itu berfungsi lagi.

### Ringkasan
*Gendou dipilih sebagai router karena hanya Gendou yang memiliki isi pada tabel `filter` dan `nat` sekaligus, ditambah rute statis. Aturan disimpan, seluruh aturan (termasuk `nat`) dan rute statis dihapus, lalu dipulihkan dua kali dengan `iptables-restore` dan `/root/gendou.sh`. Jumlah baris `iptables -S` (10), `iptables -t nat -S` (5), dan `ip route` (34) sama setelah pemulihan pertama dan kedua, dan sama dengan kondisi awal. Dua node lainnya (Pen-Pen dan Tokyo3-Core) dikerjakan Aliya.*

### Langkah Pengerjaan
1. Menyimpan aturan dengan `iptables-save > /root/gendou.rules`, lalu menyimpan `iptables -S` sebagai pembanding (`awal.txt`).
2. Menghapus seluruh aturan tabel `filter`, `nat`, dan `mangle`, mengembalikan policy ke `ACCEPT`, dan menghapus rute statis. Rute langsung (`proto kernel`) dan default route dari DHCP NAT1 dibiarkan agar Gendou tidak kehilangan koneksinya ke NAT1.
3. Memulihkan aturan dengan `iptables-restore` dan rute dengan `/root/gendou.sh` (pembungkus soal 2 sampai 5, yang idempotent).
4. Mengulang pemulihan satu kali lagi, lalu membandingkan hasil `hitung` dan `iptables -S` di tiap tahap dengan `diff`.
5. Membuktikan Gendou berfungsi lagi dari Lilith: ping 8.8.8.8 dan `deb.debian.org`.

### Command
**Gendou** — `scripts/soal20/gendou.sh` (mode `simpan`, `hapus`, `pulih`, dan `hitung`)

```
#!/bin/sh
# /root/soal20_gendou.sh -- SOAL 20: uji kebakaran (Gendou). Pakai: simpan | hapus | pulih | hitung
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
NAMA=gendou
case "$1" in
  simpan)
    iptables-save > /root/$NAMA.rules || { echo "iptables-save gagal"; exit 1; }
    echo "tersimpan: /root/$NAMA.rules ($(wc -l < /root/$NAMA.rules) baris)" ;;
  hapus)
    for t in filter nat mangle; do
      iptables -t $t -F 2>/dev/null
      iptables -t $t -X 2>/dev/null
    done
    iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
    # Hapus rute statis yang kita tambahkan (soal 3). Rute langsung (proto kernel) dan default route
    # dari DHCP NAT1 dibiarkan, supaya Gendou tidak kehilangan koneksinya ke NAT1.
    ip route show | while read -r baris; do
      case "$baris" in
        *"proto kernel"*) continue ;;
        default*) continue ;;
      esac
      ip route del $baris 2>/dev/null
    done
    echo "semua aturan iptables (termasuk nat) dan rute statis dihapus" ;;
  pulih)
    if iptables-restore < /root/$NAMA.rules; then
      if [ -f /root/$NAMA.sh ]; then sh /root/$NAMA.sh >/dev/null 2>&1; else echo "PERINGATAN: /root/$NAMA.sh tidak ada"; fi
      echo "pemulihan selesai"
    else
      echo "iptables-restore gagal"
    fi ;;
  hitung)
    echo "iptables -S        : $(iptables -S | wc -l) baris"
    echo "iptables -t nat -S : $(iptables -t nat -S | wc -l) baris"
    echo "ip route           : $(ip route | wc -l) baris"
    ip route ;;
  *) echo "pakai: sh $0 simpan|hapus|pulih|hitung" ;;
esac
```

- `iptables-save`: menyimpan seluruh aturan ke `/root/gendou.rules`.
- `-F` dan `-X` pada tabel `filter`, `nat`, dan `mangle`: mengosongkan aturan dan chain buatan (`ZONA`, `BRANKAS` tidak ada di Gendou, tetapi perintah yang sama dipakai di semua node).
- `ip route del` hanya untuk rute yang bukan `proto kernel` dan bukan default.
- `iptables-restore`: mengganti seluruh aturan sekaligus sehingga pemulihan berulang tidak menghasilkan aturan ganda.

**Verifikasi**

```
sh /root/soal20_gendou.sh simpan
sh /root/soal20_gendou.sh hitung         # kondisi awal
iptables -S > /root/awal.txt
sh /root/soal20_gendou.sh hapus
sh /root/soal20_gendou.sh hitung         # setelah dihancurkan
sh /root/soal20_gendou.sh pulih
sh /root/soal20_gendou.sh hitung         # pemulihan 1
iptables -S > /root/pulih1.txt; iptables -t nat -S > /root/pulih1_nat.txt
sh /root/soal20_gendou.sh pulih
sh /root/soal20_gendou.sh hitung         # pemulihan 2
iptables -S > /root/pulih2.txt; iptables -t nat -S > /root/pulih2_nat.txt
diff /root/pulih1.txt /root/pulih2.txt && echo "filter sama"
diff /root/pulih1_nat.txt /root/pulih2_nat.txt && echo "nat sama"
diff /root/awal.txt /root/pulih2.txt && echo "sama dengan kondisi awal"

# Lilith (bukti Gendou berfungsi)
ping -c 3 8.8.8.8
ping -c 3 deb.debian.org
```

Hasil `hitung` (baris `iptables -S` / `iptables -t nat -S` / `ip route`):

| Tahap | `iptables -S` | `iptables -t nat -S` | `ip route` |
|---|---|---|---|
| Kondisi awal | 10 | 5 | 34 |
| Setelah dihancurkan | 3 | 4 | 10 |
| Pemulihan 1 | 10 | 5 | 34 |
| Pemulihan 2 | 10 | 5 | 34 |

`diff` antara pemulihan 1 dan 2 kosong untuk tabel `filter` dan `nat`, dan sama dengan kondisi awal. Setelah pemulihan, `-P INPUT DROP`, `-P FORWARD DROP`, dan `MASQUERADE` kembali. Dari Lilith, ping 8.8.8.8 berhasil sebelum dihancurkan, gagal (100% loss) saat dihancurkan, lalu berhasil lagi setelah dipulihkan, begitu juga ping `deb.debian.org`.

![Kondisi awal](assets/Soal20/Gendou_KondisiAwal.png)

Gendou: `simpan` dan `hitung` pada kondisi awal (10 / 5 / 34).

![Dihancurkan](assets/Soal20/Gendou_Hancurkan.png)

Setelah `hapus`: 3 / 4 / 10.

![Pemulihan 1](assets/Soal20/Gendou_Pemulihan1.png)

Pemulihan pertama: kembali 10 / 5 / 34.

![Pemulihan 2](assets/Soal20/Gendou_Pemulihan2.png)

Pemulihan kedua: hasil sama dengan pemulihan pertama.

![Bukti Gendou](assets/Soal20/Gendou_Bukti.png)

`diff` kosong, policy `DROP`, dan `MASQUERADE` kembali setelah dua kali pemulihan.

![Lilith awal](assets/Soal20/Lilith_KondisiAwal.png)

Lilith sebelum dihancurkan: ping 8.8.8.8 berhasil.

![Lilith dihancurkan](assets/Soal20/Lilith_Hancurkan.png)

Lilith saat Gendou dihancurkan: ping 8.8.8.8 gagal.

![Lilith pemulihan](assets/Soal20/Lilith_Pemulihan.png)

Lilith setelah pemulihan: ping 8.8.8.8 dan `deb.debian.org` berhasil.
