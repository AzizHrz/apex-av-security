# APEX-AV — Autonomous Vehicle Security Research

> A research paper and presentation exploring how to make autonomous vehicles cryptographically secure — today and in the post-quantum era.

---

## 🚗 What is this about?

Autonomous vehicles are essentially computers on wheels. They communicate constantly — with each other, with road infrastructure, and with the cloud. That connectivity makes them powerful, but also vulnerable.

This project asks a simple question:

**How do we secure an autonomous vehicle end-to-end, from its internal CAN bus all the way to the cloud, even against future quantum computers?**

---

## 🧭 Our Journey

We started by reading existing work on automotive cybersecurity and quickly realized that current standards leave serious gaps:

- The **CAN bus** — which controls braking, steering, and throttle — has no built-in authentication
- **OTA update frameworks** like Uptane have formal specification vulnerabilities (freeze attacks, replay attacks)
- All deployed **asymmetric cryptography** (RSA, ECC) will be broken by quantum computers within the next decade
- **Sensor data** (LiDAR, GPS) is transmitted with zero integrity protection

So we designed **APEX-AV**: a layered security architecture that addresses all of these gaps.

---

## 🏗️ What we propose (APEX-AV)

| Pillar | What it does |
|--------|-------------|
| 🔐 **Crypto Foundation** | Ascon-128 for constrained ECUs, AES-128-GCM for Ethernet, ML-KEM + ML-DSA for post-quantum readiness |
| 🚘 **In-Vehicle Security** | Rule-based CAN IDS, Central Security Gateway with TrustZone, OBD-II access control, LiDAR watermarking, OS-NMA for GPS |
| 🧠 **Behavioral Monitor** | Detects abnormal vehicle operation patterns — speed, trajectory, sensor inconsistencies |
| 🕶️ **Digital Twin Dashboard** | Real-time AR/VR fleet monitoring with predictive alerting and remote remediation |

---

## 📁 Repository Contents

```
apex-av-security/
├── paper/
│   ├── apex_av_paper.tex       # Full IEEE-format LaTeX paper
│   └── apex_av_paper.pdf	
├── presentation/
│   └── apex_av_slides.pptx     # Conference presentation
└── README.md
```

---

## 👥 Authors

- **Aziz Harzeallah** — University of Tunis El Manar
- **Mohamed Aziz Omri** — University of Tunis El Manar
- Supervised by **Mr. Rachid Zagrouba**

---

## 📚 Key References

- ISO/SAE 21434 — Automotive Cybersecurity Engineering
- NIST FIPS 203/204 — ML-KEM and ML-DSA (Post-Quantum Standards)
- NIST SP 800-232 — Ascon Lightweight Cryptography
- UNECE R155/R156 — Cybersecurity & OTA Regulations
- Miller & Valasek, Black Hat 2015 — Jeep Cherokee Remote Exploit
