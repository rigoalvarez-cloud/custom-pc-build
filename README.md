# Custom PC Build

A hands-on desktop PC assembly and Windows 11 deployment project demonstrating hardware installation, cable management, firmware configuration, driver deployment, and post-build validation.

**Project status:** Initial build operational. Windows updates and final cooling/display upgrades remain pending.


![Powered-on Frieren-themed PC build](images/07-powered-on-build.jpg)

*Completed initial hardware assembly at first power-on.*

## Hardware

| Component | Specification |
| --- | --- |
| CPU | AMD Ryzen 7 9800X3D |
| Motherboard | Gigabyte X870E AORUS ELITE WIFI7 |
| Memory | Corsair Vengeance DDR5, rated at 6000 MT/s |
| Storage | Samsung 990 PRO 2 TB PCIe 4.0 NVMe SSD |
| Graphics | MSI NVIDIA GeForce RTX graphics card |
| CPU cooling | NZXT Kraken 360 mm liquid cooler |
| Power supply | MSI modular PSU |
| Case | APNX Frieren edition |
| Operating system | Windows 11 |

Exact GPU and PSU model numbers, RAM capacity, and cooler variant will be added once verified.

## Build process

1. Installed the motherboard, CPU, memory, and liquid cooler.
2. Connected the cooler's required cables and routed the wiring away from the visible motherboard area.
3. Installed the motherboard 24-pin ATX and CPU EPS power cables.
4. Connected the case front-panel power, USB-A, USB-C, and HD audio connectors.
5. Routed and secured cables behind the motherboard tray with the case's reusable straps, leaving slack at connectors.
6. Mounted and secured the modular power supply.
7. Installed the M.2 SSD using the motherboard's retention mechanism and thermal pads.
8. Installed the graphics card in the primary PCIe x16 slot, secured its rear bracket, and adjusted the anti-sag support.
9. Checked connector seating, cooling clearances, and cable routing before first power-on.

## Build gallery

### Hardware assembly

| CPU and socket | CPU and memory | Liquid cooling and motherboard wiring |
| --- | --- | --- |
| ![Ryzen CPU seated in AM5 socket](images/01-cpu-and-socket.jpg) | ![CPU and DDR5 memory installed](images/02-cpu-and-memory.jpg) | ![Liquid cooler and routed motherboard cables](images/03-aio-and-front-cabling.jpg) |

### Cable management and expansion hardware

| Rear cable routing | Power supply installation | Graphics card installation |
| --- | --- | --- |
| ![Cables secured behind the motherboard tray](images/04-rear-cable-management.jpg) | ![Mounted MSI modular power supply](images/05-power-supply-installation.jpg) | ![Graphics card seated in the primary PCIe slot](images/06-graphics-card-installation.jpg) |

### Initial system validation

| First POST | Windows deployment | Driver verification |
| --- | --- | --- |
| ![First successful boot into UEFI](images/08-first-post.jpg) | ![Windows 11 installation in progress](images/09-windows-installation.jpg) | ![Device Manager after driver installation](images/10-driver-verification.jpg) |

*Photographs have been cropped and identification codes redacted for privacy. Image metadata has been removed.*

## UEFI configuration and OS deployment

- Successfully completed the first power-on self-test (POST).
- Handled the initial new-CPU/fTPM prompt on the fresh system.
- Confirmed CPU and system temperature readings in UEFI.
- Enabled the memory EXPO profile for DDR5-6000 operation.
- Completed a clean Windows 11 installation on the NVMe drive.

## Driver and software deployment

- AMD chipset drivers
- Motherboard networking and other required device drivers
- NVIDIA graphics driver
- Corsair iCUE
- NZXT CAM

Device Manager was rechecked after installing drivers; the previously visible unidentified devices and warning indicators were no longer present in the follow-up view.

## Troubleshooting and technical decisions

| Observation | Approach and outcome |
| --- | --- |
| Restricted cable-routing space near the CPU fan header | Adjusted routing around the motherboard tray rather than forcing a short cable behind it. |
| Tight front USB 3.x connector | Checked orientation and seating; routed the cable with a controlled bend to reduce connector strain. |
| Initial new-CPU/fTPM prompt | Completed initial firmware setup on the fresh Windows installation path. |
| GPU support pad raised the card excessively | Adjusted the support position to avoid excessive upward force; final clearance and contact should be rechecked with the cooling upgrade. |
| Samsung Magician installer unavailable | Deferred SSD firmware update instead of installing an unverified executable; confirmed normal drive operation. |

## Validation

| Check | Result |
| --- | --- |
| First POST | Passed |
| Windows 11 installation | Completed |
| DDR5 EXPO profile | Enabled, rated 6000 MT/s |
| CPU temperature in UEFI | 34 °C |
| System temperature in UEFI | 27 °C |
| SSD functionality | Verified |
| CPU, RAM and GPU stability/performance checks | Reported passed |
| Driver verification | Completed |
| Windows updates | Pending completion |

The temperatures above are UEFI readings, not load-test measurements. Detailed test logs, benchmark scores, and durations were not recorded in this write-up.

## Remaining work

- [ ] Complete Windows updates.
- [ ] Install four additional case fans.
- [ ] Install the internal display.
- [ ] Recheck GPU support contact and fan clearance.
- [ ] Revalidate cooling and airflow under load after the final fan installation.
- [ ] Revisit SSD firmware through Samsung's official tools when available.

## Skills demonstrated

- Desktop hardware assembly and component handling
- ATX/EPS power and front-panel connector identification
- Cable routing and mechanical installation
- UEFI configuration and POST troubleshooting
- Windows 11 deployment and device-driver management
- Hardware monitoring and system validation
- Technical documentation and change tracking

This project serves as a practical hardware and operating-system deployment exercise aligned with foundational IT support and CompTIA A+ skills.
