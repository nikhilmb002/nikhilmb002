<div align="center">

<img src="assets/banner.svg" alt="nikhil-mb boot log" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/ARM-0a0e14?style=flat-square&logo=arm&logoColor=00e5ff&labelColor=0a0e14&color=1c2430"/>
<img src="https://img.shields.io/badge/ZEPHYR-0a0e14?style=flat-square&logo=zephyrproject&logoColor=00e5ff&labelColor=0a0e14&color=1c2430"/>
<img src="https://img.shields.io/badge/LINUX-0a0e14?style=flat-square&logo=linux&logoColor=00e5ff&labelColor=0a0e14&color=1c2430"/>
<img src="https://img.shields.io/badge/C-0a0e14?style=flat-square&logo=c&logoColor=00e5ff&labelColor=0a0e14&color=1c2430"/>

</div>

<br/>

### `// 00 · SYSTEM`

```
nikhil@bengaluru
────────────────
OS        : Embedded Linux · Zephyr RTOS
HOST      : Truminds × Qualcomm (SDE-1)
KERNEL    : C · Embedded C · C++
SHELL     : Bash · PowerShell
DEBUG     : JTAG · GDB · CMM · dmesg
SECURITY  : LUKS · TPM2 · boot integrity
UPTIME    : 1.5+ years
STATUS    : open to embedded / RTOS roles
```

<br/>

### `// 01 · MEMORY MAP`

```
0x0000_0000  ┌──────────────────────────────────────────────┐
             │ FIRMWARE   Zephyr · devicetree · Kconfig     │
             │            west · MCUboot · boot flow        │
0x1000_0000  ├──────────────────────────────────────────────┤
             │ KERNEL     modules · char drivers · IOCTL    │
             │            IRQ handling · kernel debugging   │
0x2000_0000  ├──────────────────────────────────────────────┤
             │ BUS        UART · SPI · I2C · GPIO · CAN     │
0x3000_0000  ├──────────────────────────────────────────────┤
             │ SECURITY   LUKS · TPM-backed keys            │
             │            boot integrity monitoring         │
0x4000_0000  ├──────────────────────────────────────────────┤
             │ POWER      CPUfreq · CPUidle · PID tuning    │
0x5000_0000  └──────────────────────────────────────────────┘
```

<br/>

### `// 02 · PROJECTS`

| project | description |
|:--|:--|
| **zephyr/upstream** | Merged contributions to the Zephyr Project |
| [**secureboot-sentinel**](https://github.com/nikhilmb002/REPO_NAME) | Open-source C daemon for TPM2 / UEFI / LUKS boot integrity monitoring |
| [**gpio-chardev**](https://github.com/nikhilmb002/REPO_NAME) | Linux kernel driver with GPIO interrupt handling, `file_operations` (open, read, write, ioctl), IRQ registration and `/dev` interface |
| [**sysmon**](https://github.com/nikhilmb002/REPO_NAME) | htop-style terminal monitor in C using ncurses, pthreads, double-buffered state and `/proc` |

<br/>

### `// 03 · NEXT BUILDS`

| target | scope | state |
|:--|:--|:-:|
| **secure-ota** | MCUboot signed images, dual-slot flash layout, MCUmgr updates, rollback on failed boot | `queued` |
| **usb-composite** | Native USB OTG on ESP32-S3: SD-card mass storage plus CDC-ACM serial | `queued` |

<br/>

### `// 04 · TELEMETRY`

<div align="center">

<img height="150" src="https://github-readme-stats.vercel.app/api?username=nikhilmb002&show_icons=true&hide_border=true&bg_color=0a0e14&title_color=00e5ff&icon_color=39ff9c&text_color=9aa5b1&ring_color=00e5ff"/>
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nikhilmb002&layout=compact&hide_border=true&bg_color=0a0e14&title_color=00e5ff&text_color=9aa5b1"/>

</div>

<br/>

### `// 05 · CONNECT`

```
linkedin : linkedin.com/in/nikhil-mb
email    : nikhilmb002@gmail.com
github   : github.com/nikhilmb002
```

<div align="center"><sub><code>$ exit 0</code></sub></div>
