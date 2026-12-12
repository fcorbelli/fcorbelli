<div align="center">

<img width="200" height="150" alt="io_piccolo" src="https://github.com/user-attachments/assets/d4bf3d56-449d-4c66-9387-17bfce959d07" />


# dott. Franco Corbelli

> *I build fast, append-only backup tools that survive ransomware - and forensic imaging tools*

Developer from Italy &nbsp;·&nbsp; ⚙️ Systems programmer &nbsp;·&nbsp; 🗜 Compression enthusiast &nbsp;·&nbsp; 🔍 Digital forensics

<a href="http://www.francocorbelli.it">
<img src="https://img.shields.io/badge/Website-francocorbelli.it-blue?style=for-the-badge&logo=google-chrome&logoColor=white"/>
</a>

<img src="https://visitor-badge.laobi.icu/badge?page_id=fcorbelli.fcorbelli"/>

</div>

---

## 👋 About Me

I'm an Italian developer interested in **making data last forever** - safely, efficiently, and without trusting the cloud with your secrets.

My focus areas:

| 🗜 Compression | 🛡 Anti-ransomware | 💾 Backup & Recovery | 🔍 Digital Forensics |
|:-:|:-:|:-:|:-:|
| Efficient algorithms | Append-only writes | Incremental transfers | Forensic disk imaging |
| Long-term archival | Immutable history | Cross-platform tools | SHA-256 chain of custody |

I also happen to love 🐱 **Ragdoll** and **Norwegian Forest Cats**.

---

## 🚀 Featured Projects



### 🗜 [zpaqfranz](https://github.com/fcorbelli/zpaqfranz)

**High-performance compression, deduplicated backup, disaster recovery and digital forensics - in a single tool.**

Built on Dr. Matt Mahoney's ZPAQ technology, zpaqfranz goes far beyond traditional archiving.

| ⚡ Up to 3× faster than 7-Zip | 🚀 1 GB/s+ throughput | ⏱️ Under 30s image updates |
|:---:|:---:|:---:|
| High-speed compression | Real-world performance | Live Windows system backups |

#### ⚡ Performance & Compression

- **Blazing-fast compression** - hardware acceleration, massive multicore parallelism and high-speed SSD support.
- **1 GB/s+ real-world throughput** - scales from low-power NAS devices to high-end workstations and servers.

### Compressing debian 12 VM, Ryzen 7950X3D, NVMe to NVMe  
https://github.com/user-attachments/assets/22063f01-5e68-4eae-aec8-9f9e1c60f427
- **Advanced deduplication** - avoid storing the same data twice, saving storage space and bandwidth.
- **Fully portable** - no installation required.


#### 💾 Live Backup & Disaster Recovery

- **Live Windows disk imaging** - back up the C: partition without shutting down the computer.
- **Sub-30-second incremental image updates** - powered by deduplication, without installing backup software.
### Update (NVMe to NVMe) on AMD Ryzen 7900 of ~480GB Windows 11 C: 
https://github.com/user-attachments/assets/935ad7c7-eeb0-4ef3-babf-6ce03fd22c72

- **Mount archives as filesystems** - browse backup contents and recover individual files with ease.
- **File-level backup and restore of C:** - back up and restore Windows system files with maximum compression efficiency.
- **Versioned backups** - recover previous versions of your data without losing backup history.

#### 🛡️ Security & Ransomware Resistance

- **Append-only architecture** - preserve previous backup versions without overwriting existing data.
- **Dual-layer encryption** - use AES, ChaCha, or BOTH on the same archive.
- **Advanced integrity verification** - from fast checks to paranoid-level data verification.
- **Long-term archival** - retain decades of data and historical file versions.

#### ☁️ Cloud, NAS & Virtualization

- **Easy cloud integration** - Google Drive and other cloud storage providers.
- **Bandwidth-efficient transfers** - upload only appended archive data where supported.
- **Native NAS support** - including QNAP and Synology, even on low-power hardware.
- **Native VMware ESXi support** - runs directly INSIDE the ESXi hypervisor.
- **Proxmox integration** - dedicated encrypted and deduplicated backups.
- **ZFS support** - dedicated functionality for ZFS environments.
- **MySQL/MariaDB backups** - space-efficient database archiving via mysqldump.
- **Cross-platform** - Windows, Linux, macOS, FreeBSD, Solaris and more.

#### 🔍 Digital Forensics

- **Bit-perfect forensic disk imaging.**
- **SHA-256 integrity verification.**
- **Acquisition reports and chain-of-custody support.**

<div align="center">

**One tool. Multiple platforms. Decades of data.**

<img src="https://www.francocorbelli.it/zpaqfranz/zpaqfranz.jpg" height="200"/>

[![GitHub stars](https://img.shields.io/github/stars/fcorbelli/zpaqfranz?style=social)](https://github.com/fcorbelli/zpaqfranz)
&nbsp;
<a href="https://sourceforge.net/projects/zpaqfranz/">
<img src="https://img.shields.io/badge/SourceForge-zpaqfranz-orange?style=flat&logo=sourceforge"/>
</a>

**⭐ Please leave a review on SourceForge - it really helps!**

</div>

*Performance figures depend on hardware, dataset,
compression settings and the amount of changed data.
Designed to take full advantage of modern hardware.*

---

### 🐱 [catpaq](https://github.com/fcorbelli/catpaq)

**Open-source cross-platform GUI for zpaqfranz**

Makes ZPAQ technology accessible to everyone - no command line needed.

- 🖥️ Portable GUI for Windows, macOS, Linux
- ⚡ Compile once, run almost identically everywhere
- 🎯 Designed for non-experts

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/fcorbelli/catpaq?style=social)](https://github.com/fcorbelli/catpaq)
&nbsp;
<a href="https://sourceforge.net/projects/catpaq/">
<img src="https://img.shields.io/badge/SourceForge-catpaq-orange?style=flat&logo=sourceforge"/>
</a>

**⭐ Please leave a review on SourceForge - it really helps!**

</div>

---

## 🛡 Ransomware-Resistant Backup Philosophy

Most backup tools overwrite old data. That's a ransomware's best friend.

My approach is different:

```
Traditional backup:  v1 → v2 → v3   (v1 and v2 are GONE)
zpaqfranz:           v1 + v2 + v3   (ALL versions kept FOREVER)
```

**Core principles:**
- ✅ **Never overwrite** - always append
- ✅ **Incremental** - only changes are transferred
- ✅ **Verifiable** - checksums on everything
- ✅ **Cloud-compatible** - works with any storage that supports append

---

## 🔍 Digital Forensics

zpaqfranz includes dedicated extensions for **computer forensics and legal evidence handling**, following Italian and international standards.

### Forensic disk imaging
- 📀 **Bit-perfect image acquisition** - full sector-by-sector copies of drives and media
- 🔐 **SHA-256 hashing** - the standard required by Italian law (*Legge 48/2008*) for evidence integrity
- 📋 **Automatic acquisition reports** - timestamped logs ready for court submission
- 🔗 **Chain of custody support** - every operation is logged and verifiable

### Why SHA-256 matters in Italian forensics
Italian law (*Legge 48/2008*, ratifying the Budapest Convention on Cybercrime) mandates that digital evidence must be acquired without alteration and its integrity verified with a cryptographic hash. SHA-256 is the accepted standard in Italian courts and law enforcement.

```
Acquire image  →  Compute SHA-256  →  Store in ZPAQ archive  →  Hash never changes
     ↓                  ↓                      ↓                       ↓
  Bit-perfect       Court-admissible       Append-only              Tamper-proof
```

This makes zpaqfranz a practical tool not just for IT professionals, but also for **CTU (Consulenti Tecnici d'Ufficio)**, **lawyers**, and **law enforcement** dealing with digital evidence in Italy.

---

## 🛠 Languages and Tools

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" height="40" title="C++"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/gcc/gcc-original.svg" height="40" title="GCC"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="40" title="Linux"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/debian/debian-original.svg" height="40" title="Debian"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apache/apache-original.svg" height="40" title="Apache"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="40" title="MySQL"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg" height="40" title="PHP"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jquery/jquery-original.svg" height="40" title="jQuery"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vim/vim-original.svg" height="40" title="Vim"/>

</div>

---

## 🔥 GitHub Stats

<div align="center">

<img src="https://streak-stats.demolab.com?user=fcorbelli&theme=dark&border_radius=5"/>

<br><br>


<img src="https://readme-stats-fc.vercel.app/api?username=fcorbelli&show_icons=true&theme=dracula"/>
&nbsp;
<img src="https://readme-stats-fc.vercel.app/api/top-langs/?username=fcorbelli&layout=compact&theme=dracula"/>

</div>

---

## 📈 Activity Graph

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=fcorbelli&theme=dracula"/>

</div>

---

## 🐍 Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fcorbelli/fcorbelli/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fcorbelli/fcorbelli/output/snake.svg"/>
  <img alt="contribution snake animation" src="https://raw.githubusercontent.com/fcorbelli/fcorbelli/output/snake.svg"/>
</picture>

</div>

---

## 🙏 Credits

The **ZPAQ compression technology** was created by **[Dr. Matt Mahoney](https://mattmahoney.net/)**.
All major credit for the underlying technology goes to him.

---

<div align="center">

⭐ If you find my work useful, consider **starring the repos** or **leaving a review on SourceForge**

</div>
