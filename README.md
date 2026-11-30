<div align="center">

<!-- Emerald Cyber Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:011c16,45:047857,100:10b981&height=220&section=header&text=Tris860&fontSize=74&fontColor=ecfdf5&animation=fadeIn&fontAlignY=36&desc=Edge-to-Cloud%20Systems%20%26%20Full-Stack%20Engineer%20%7C%20Kigali%2C%20Rwanda&descAlignY=58&descSize=16" width="100%" />

<!-- High-Signal Value Proposition Typing Banner -->
<a href="https://github.com/Tris860">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=19&pause=1100&color=10B981&center=true&vCenter=true&width=780&lines=Shipping+Production+IoT+%26+Full-Stack+Systems+That+Work+Offline+%26+In+The+Cloud;ESP32%2FESP8266+Firmware+%E2%80%A2+FastAPI+%26+WebSockets+%E2%80%A2+PostgreSQL+%26+Redis;Deployed+Hardware+%40+%C3%89cole+Le+Petit+Prince+%7C+IEEE+UR+Space+Telemetry;Computer+%26+Software+Engineering+%40+UR-CST+%7C+Tris+Tech+Hub" alt="Typing SVG" />
</a>

<br/>

<!-- Recruiter Credibility & Signal Badges -->
<img src="https://img.shields.io/badge/Status-Open%20to%20High--Impact%20Roles-10B981?style=for-the-badge&logo=statuspage&logoColor=011c16" />
<img src="https://img.shields.io/badge/Production-Live%20School%20%26%20Campus%20Systems-059669?style=for-the-badge&logo=checkmarx&logoColor=white" />
<img src="https://img.shields.io/badge/IEEE%20UR-GRACE--1%20SBSP%20Telemetry-047857?style=for-the-badge&logo=ieee&logoColor=white" />
<img src="https://img.shields.io/badge/Fluent-EN%20%7C%20FR%20%7C%20RW-065F46?style=for-the-badge&logo=googletranslate&logoColor=white" />

</div>

---

### `01 //` Why Hire Me: Edge-to-Cloud Execution

Most developers stay either in the browser or on the breadboard. **I engineer the entire vertical stack**—from bare-metal microcontroller firmware and real-time clock hardware up to asynchronous Python APIs, WebSocket telemetry streams, and responsive web interfaces.

* **Proven Production Ownership:** Designed, built, and deployed the **Automated Timing System (ATS)** at *École Le Petit Prince*—engineered with dual cloud-sync and standalone **DS3231 RTC** offline failover plus **Over-The-Air (OTA)** firmware updates so mission-critical schedules never miss a beat during power or network drops.
* **Aerospace & R&D Telemetry:** Active technical innovator at **IEEE UR Student Branch / Binary Hub**, architecting telemetry communications for the **GRACE-1 Space-Based Solar Power (SBSP)** initiative alongside applied computer vision prototypes.
* **Full-Stack Product Delivery:** Built and shipped real-world platforms at **Tris Tech Hub** (**PitchSlot**, **Smart Umuganda**, **Kigali Road Rules**) solving campus booking, civic coordination, and public safety workflows.

---

### `02 //` Production Systems & Architecture Deep-Dives

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="left">🔔 <a href="https://github.com/Tris860/ATS">Automated Timing System (ATS)</a></h4>
      <p><b>Role:</b> Lead Firmware & Full-Stack Architect<br/>
      <b>Deployment:</b> Live in production @ <i>École Le Petit Prince</i></p>
      <p>Hybrid cloud-synced and standalone automated school bell controller built to survive zero-internet environments without time drift.</p>
      <code>ESP32</code> <code>C++</code> <code>DS3231 RTC</code> <code>OTA</code> <code>WebSockets</code> <code>Python</code>
    </td>
    <td width="50%" valign="top">
      <h4 align="left">🛰️ GRACE-1 SBSP Telemetry & CV</h4>
      <p><b>Role:</b> Hardware-Software Integration & Telemetry<br/>
      <b>Affiliation:</b> <i>IEEE UR Student Branch / Binary Hub</i></p>
      <p>Real-time telemetry pipeline and hardware-software integration for Space-Based Solar Power (SBSP) research, paired with computer vision prototypes.</p>
      <code>Embedded C/C++</code> <code>Python</code> <code>WebSockets</code> <code>Telemetry</code> <code>CV</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4 align="left">🏟️ PitchSlot — Campus Sports Booking</h4>
      <p><b>Role:</b> Full-Stack & Database Engineer<br/>
      <b>Affiliation:</b> <i>Tris Tech Hub</i></p>
      <p>Conflict-free sports facility reservation and scheduling engine built for high-concurrency student and campus team bookings.</p>
      <code>FastAPI / Flask</code> <code>PostgreSQL / MySQL</code> <code>Redis</code> <code>JavaScript</code>
    </td>
    <td width="50%" valign="top">
      <h4 align="left">🇷🇼 Smart Umuganda & Kigali Road Rules</h4>
      <p><b>Role:</b> Full-Stack Web Developer<br/>
      <b>Affiliation:</b> <i>Tris Tech Hub</i></p>
      <p>Civic engagement platform streamlining community Umuganda coordination alongside an interactive road-safety and traffic rules web application.</p>
      <code>Python</code> <code>PHP</code> <code>SQL</code> <code>Firebase</code> <code>HTML5 / CSS3</code>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 Click to Inspect System Architecture: How ATS Guarantees Zero-Downtime Scheduling</b></summary>
<br/>

```text
┌──────────────────────┐    WebSockets / REST    ┌──────────────────────────┐
│   Admin Web Portal   │ ◄─────────────────────► │   Cloud Sync & Auth      │
│  (Schedule & Logs)   │                         │  (FastAPI / Firebase)    │
└──────────────────────┘                         └────────────┬─────────────┘
                                                              │
                                                 OTA Firmware & Schedule Sync
                                                              │
                                                              ▼
┌──────────────────────┐    I2C Bus (Failover)   ┌──────────────────────────┐
│  DS3231 Precision    │ ◄─────────────────────► │   ESP32 Core Controller  │
│  RTC + Battery Backup│                         │  (Relay Trigger & Watch) │
└──────────────────────┘                         └──────────────────────────┘
