# 📘 OptiSort Wiki

Welcome to the documentation for **OptiSort**! This wiki will guide you through installation, usage, and contribution guidelines.
Additionally, some technical information are reported here.

---

## 📑 Table of Contents
- [🔍 Introduction](#-introduction)
- [⚙️ Requirements](#-requirements)
- [📄 Network](#-network)
- [📦 Installation](#-installation)
- [🚀 Usage](#-usage)
- [🛠 Contributing](#-contributing)


---

## 🔍 Introduction

**OptiSort** focuses on developing an automatic optical sorting station designed for sorting of tiny objects. It's a project developed at the Smart Mini Factory lab of the Free University of Bozen/Bolzano (Italy).

---

## ⚙️ Requirements

Make sure you have the following installed:
- [x] Python >= 3.9
- [x] Git
- [x] ACE 3.6: [download](https://eur03.safelinks.protection.outlook.com/?url=https%3A%2F%2Fassets.omron.com%2Fm%2F4114f21fd81414b3%2Foriginal%2FAce-3-6-3-100.zip&data=05%7C02%7CDavide.Galli%40student.unibz.it%7Ccc669ee2a9964139d48708dc7e54e4bd%7C9251326703e3401a80d4c58ed6674e3b%7C0%7C0%7C638524152787011926%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=HICRFHP6la1MywCcsEWS5CdEKj%2FnG6X2QI%2BvUIjjBZs%3D&reserved=0)

!! ACE 3.6 installation may fail installing some components (OPC, DirectX): if this happens enter the installation folder and launch the failed installers manually

---

## 📄 Network


![Untitled Diagram drawio](https://github.com/user-attachments/assets/d4899ac1-8662-4167-869d-c78d3eae4c23)


### Camera 1

**Model:** Basler scA1300-32gm

|              | Old (Proximity network) | New ( PoE switch) |
| :---------------- | :------: | :---: |
| IP address        |   10.10.238.64   | 10.90.90.2 |
| Submask           |   255.255.255.0   | 255.0.0.0 |
| Gateway    |  10.10.238.254   | 10.90.90.90 |

### Camera 2

**Model:** uEye UI-5240CP-M-GL

|               |  New ( PoE switch) |
| :------------ |  :----------------: |
| IP address    | 10.90.90.1        |
| Submask       | 255.0.0.0          |
| Gateway       | 10.90.90.90        |

### Feeding system

**Model:** Flexibowl 500

|              | Old (Proximity network) | New ( PoE switch) |
| :---------------- | :------: | :----: |
| IP address        |   10.10.238.38   | 10.90.90.20 |
| Submask           |   255.255.255.0   | 255.0.0.0 |
| Gateway    |  10.10.238.254   | 10.90.90.90 |

 ### Switch PoE

**Model:** D-Link DGS-1100-08P

|              |  New ( PoE switch) |
| :---------------- |  :----: |
| IP address         | 10.90.90.90 |
| Submask             | 255.0.0.0 |

### Main Pc

**Model:** Lenovo M75q Gen2

|                   | New (Proximity network) | New ( PoE switch) |
| :---------------- | :---------------------: | :---------------: |
| IP address        |  10.10.238.33           | 10.90.90.91       |
| Submask           |  255.255.255.0          | 255.0.0.0         |
| Gateway           |  10.10.238.254          | 10.90.90.90       |

### Robotic arm

**Model:** Adept Omron sCobra 600

|                   | New (Proximity network) | New ( PoE switch) |
| :---------------- | :---------------------: | :---------------: |
| IP address        |  10.10.238.33           | 10.90.90.60       |
| Submask           |  255.255.255.0          | 255.0.0.0         |
| Gateway           |  10.10.238.254          | 10.90.90.90       |

---

## 📦 Installation


