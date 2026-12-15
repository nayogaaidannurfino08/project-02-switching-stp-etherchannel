# Project 2: Enterprise Layer 2 Switching, Rapid PVST+, LACP EtherChannel & Port Hardening

Dokumentasi lab jaringan Layer 2 menggunakan **Cisco Packet Tracer** yang mengimplementasikan segmentasi VLAN, pencegahan *switching loop* menggunakan **Rapid PVST+**, agregasi tautan (*link aggregation*) dengan **LACP EtherChannel**, pengamanan port akses melalui **PortFast** & **BPDU Guard**, serta *device hardening* (SSHv2 & VLAN blackhole).

---

## 1. Topologi Jaringan

![Topologi Switching STP EtherChannel](topology-switching-stp-etherchannel.png)

> File simulasi Packet Tracer: [`project-02-switching-stp-etherchannel.pkt`](project-02-switching-stp-etherchannel.pkt)

---

## 2. Peran Perangkat & Tabel Pengalamatan

### A. Perangkat Switch (Cisco Catalyst 2960-24TT)

| Hostname | Peran Spanning Tree (STP) | Bridge Priority | MAC Address | File Konfigurasi |
| :--- | :--- | :--- | :--- | :--- |
| **SW-1** | **Root Bridge Primary** | `24576` (`24586` VLAN 10) | `0010.11C9.554C` | [`configs/sw-1-running-config.txt`](configs/sw-1-running-config.txt) |
| **SW-2** | **Root Bridge Secondary** | `28672` (`28682` VLAN 10) | `0030.A301.A1EE` | [`configs/sw-2-running-config.txt`](configs/sw-2-running-config.txt) |
| **SW-3** | **Non-Root Switch** | `32768` (`32778` VLAN 10) | `000C.CF73.6174` | [`configs/sw-3-running-config.txt`](configs/sw-3-running-config.txt) |

### B. End Devices & Segmentasi VLAN

| Hostname | Terhubung ke | VLAN | IP Address | Subnet Mask |
| :--- | :--- | :--- | :--- | :--- |
| **PC-1** | SW-1 (`Fa0/4`) | VLAN 10 | `192.168.10.1` | `255.255.255.224` (`/27`) |
| **PC-2** | SW-2 (`Fa0/4`) | VLAN 10 | `192.168.10.2` | `255.255.255.224` (`/27`) |
| **PC-3** | SW-3 (`Fa0/3`) | VLAN 20 | `192.168.20.1` | `255.255.255.224` (`/27`) |
| **PC-4** | SW-1 (`Fa0/5`) | VLAN 20 | `192.168.20.2` | `255.255.255.224` (`/27`) |

---

## 3. Ringkasan Konfigurasi & Keamanan

* **VLAN Segmentation & 802.1Q Trunking**
  * Mengalokasikan **VLAN 10** dan **VLAN 20** untuk trafik pengguna.
  * Mengonfigurasi seluruh jalur antar-switch (`SW-1`, `SW-2`, `SW-3`) sebagai `switchport mode trunk` dengan pembatasan VLAN (`switchport trunk allowed vlan 10,20`).
* **LACP EtherChannel (`Port-channel1`)**
  * Menggabungkan dua tautan fisik (`Fa0/1` & `Fa0/2`) antara **SW-1** dan **SW-2** menggunakan protokol **LACP** (`channel-group 1 mode active`) menjadi satu antarmuka logis `Po1` untuk meningkatkan kapasitas bandwidth dan redundansi fisik.
* **Rapid PVST+ & Root Bridge Election**
  * Mengaktifkan `spanning-tree mode rapid-pvst` di seluruh switch untuk mempercepat waktu konvergensi.
  * Menetapkan **SW-1** sebagai Root Primary (`priority 24576`) dan **SW-2** sebagai Root Secondary (`priority 28672`), sehingga port `Fa0/1` di **SW-3** otomatis berstatus `Altn BLK` (Blocking) pada kondisi normal guna mencegah Layer 2 loop.
* **Edge Port Security & Unused Port Hardening**
  * Mengaktifkan **PortFast** (`spanning-tree portfast`) dan **BPDU Guard** (`spanning-tree bpduguard enable`) pada seluruh port akses aktif (`SW-1 Fa0/4–5`, `SW-2 Fa0/4`, `SW-3 Fa0/3`).
  * Memindahkan seluruh port yang tidak terpakai ke **VLAN 999** (*Blackhole VLAN*) dan menonaktifkannya (`shutdown`).
* **Switch Management Hardening**
  * Mengamankan akses remote menggunakan **SSH versi 2** (`transport input ssh` pada `line vty 0 15`) dengan autentikasi lokal terenkripsi (`username ADMIN secret`, `enable secret`, `service password-encryption`), `exec-timeout 5 0`, `logging synchronous`, `no ip domain-lookup`, serta peringatan `banner motd`.

---

## 4. Hasil Verifikasi & Pengujian

Seluruh bukti pengujian CLI dan tangkapan layar tersimpan pada file-file berikut:

| Skenario Pengujian | File Log (CLI/CMD) | Bukti Screenshot | Hasil |
| :--- | :--- | :--- | :--- |
| **Konektivitas VLAN 10** (`PC-2` → `PC-1`) | [`verify-ping-vlan10.txt`](verify-ping-vlan10.txt) | [`verify-ping-vlan10.png`](verify-ping-vlan10.png) | Sukses (`0% loss`) |
| **Konektivitas VLAN 20** (`PC-4` → `PC-3`) | [`verify-ping-vlan20.txt`](verify-ping-vlan20.txt) | [`verify-ping-vlan20.png`](verify-ping-vlan20.png) | Sukses (`0% loss`) |
| **Konfigurasi Trunking** | [`verify-trunk-all-switches.txt`](verify-trunk-all-switches.txt) | - | Trunk aktif pada VLAN 10, 20 |
| **LACP EtherChannel (`Po1`)** | [`verify-etherchannel-lacp.txt`](verify-etherchannel-lacp.txt) | - | Status `SU` (Layer 2 Up) & `P` (Bundled) |
| **Root Bridge Before/After** | [`verify-stp-root-before-after.txt`](verify-stp-root-before-after.txt) | - | SW-1 terverifikasi sebagai Root Bridge |
| **Failover & Konvergensi Rapid PVST+** | [`verify-rapid-pvst-convergence.txt`](verify-rapid-pvst-convergence.txt) | - | Otomatis pindah ke jalur SW-3 (6 RTO) |
| **BPDU Guard & Err-Disabled Recovery** | [`verify-bpduguard-errdisabled-test.txt`](verify-bpduguard-errdisabled-test.txt) | - | Port `Fa0/5` langsung `err-disabled` saat terima BPDU & pulih setelah `shutdown`/`no shutdown` |

