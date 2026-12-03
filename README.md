
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=45&pause=100&color=00E5FF&center=true&vCenter=true&width=750&height=90&lines=SENTINEL-X+%F0%9F%93%A1" alt="SENTINEL-X Animated Title">
</p>

<h3 align="center">LoRa-Based Distributed Tactical Communication & Situational Awareness System</h3>

<p align="center">
  <i>Connecting field devices. Delivering intelligence. Enabling real-time awareness.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-00C853?style=for-the-badge&logo=checkmarx&logoColor=white">
  <img src="https://img.shields.io/badge/ESP32-Hardware-black?style=for-the-badge&logo=espressif">
  <img src="https://img.shields.io/badge/LoRa-Wireless%20Communication-7B2CBF?style=for-the-badge">
  <img src="https://img.shields.io/badge/Python-Backend-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi">
  <img src="https://img.shields.io/badge/WebSockets-Real--Time-6A5ACD?style=for-the-badge">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Embedded%20Systems-ESP32-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Database-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/Communication-LoRa-orange?style=flat-square">
  <img src="https://img.shields.io/badge/Platform-IoT-informational?style=flat-square">
</p>

---

## 🌐 01. The Mission

**SENTINEL-X** is an integrated hardware and software communication platform designed to establish connectivity between distributed field devices and a centralized situational-awareness dashboard.

Built around **ESP32 and LoRa technology**, the system collects, transmits, processes, and visualizes field information through an integrated communication pipeline.

From wireless data transmission to live dashboard updates, SENTINEL-X brings embedded systems, multimedia communication, backend infrastructure, and real-time monitoring together.

> **One network. Multiple devices. Real-time information.**

---

## ⚡ 02. System Capabilities

<table>
<tr>
<td width="50%">

### 📡 LoRa Communication
- Wireless communication between field nodes.
- ESP32-based hardware integration.
- Long-range data transmission.
- Receiver-side data handling.

</td>
<td width="50%">

### 📍 GPS Integration
- Location data collection.
- GPS information transmission.
- Device location awareness.

</td>
</tr>
<tr>
<td width="50%">

### 📸 Image Transmission
- Camera-based image capture.
- Image data transmission.
- Backend media processing.
- Dashboard image visualization.

</td>
<td width="50%">

### 🎙️ Audio Communication
- Audio recording.
- ADPCM-based audio handling.
- Audio decoding and WAV conversion.
- Frontend audio playback.

</td>
</tr>
<tr>
<td width="50%">

### ⚙️ Backend Infrastructure
- FastAPI REST endpoints.
- Message and device management.
- Alert management.
- Supabase integration.

</td>
<td width="50%">

### 🔴 Real-Time Monitoring
- WebSocket communication.
- Live event broadcasting.
- Dashboard updates.
- Multimedia event handling.

</td>
</tr>
</table>

---

## 🏗️ 03. System Architecture

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=25&pause=1000&color=00E5FF&center=true&vCenter=true&width=750&height=55&lines=SYSTEM+ARCHITECTURE;HARDWARE+%E2%86%92+BACKEND+%E2%86%92+DASHBOARD;REAL-TIME+COMMUNICATION" alt="Animated Architecture Heading">
</p>

<p align="center">
  <b>From the field to the dashboard — one integrated communication pipeline.</b>
</p>

```mermaid
flowchart TD
    A["📡 ESP32 Field Devices"] <-->|"LoRa Communication"| B["📶 LoRa Receiver"]
    B <--> C["🐍 Python Serial Bridge"]
    C <--> D["⚡ FastAPI Backend"]

    D --> E["REST API"]
    D <--> F["WebSocket Server"]

    D <--> G[("Supabase PostgreSQL")]
    D <--> H[("Supabase Storage")]

    E <--> I["🖥️ Web Dashboard"]
    F <--> I

    H --> I
```

### 🔄 How It Works

| Stage | Operation |
|---|---|
| 01 | ESP32 devices collect information from connected modules. |
| 02 | Data is transmitted wirelessly using LoRa. |
| 03 | The receiver obtains incoming communication packets. |
| 04 | Python serial bridge transfers received data to the backend. |
| 05 | FastAPI processes messages, device information, and alerts. |
| 06 | Supabase handles persistent data and media storage. |
| 07 | WebSockets distribute real-time events. |
| 08 | The frontend dashboard displays incoming information. |

---

## 🧰 04. Technology Arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,cpp,arduino,js,react,nodejs,postgres,git,github" />
</p>

| Category | Technologies |
|---|---|
| Microcontroller | ESP32 |
| Wireless Communication | LoRa |
| Embedded Development | Arduino / C++ |
| Location Tracking | GPS |
| Hardware Integration | Serial Communication |
| Backend | Python, FastAPI |
| Real-Time Communication | WebSockets |
| Data Validation | Pydantic |
| Application Server | Uvicorn |
| Database | Supabase PostgreSQL |
| Media Storage | Supabase Storage |
| Frontend | Web Technologies |
| Testing | pytest, FastAPI TestClient |
| Version Control | Git, GitHub |

---

## 🧠 05. Backend Engineering

The backend acts as the central processing layer of SENTINEL-X, connecting hardware communication with database services and the frontend dashboard.

### ⚡ FastAPI REST Services

| Module | Function |
|---|---|
| Health | API health monitoring |
| Messages | Message creation and retrieval |
| Devices | Device information management |
| Alerts | Alert creation, retrieval, and resolution |
| Media | Media handling and storage operations |

### 🔌 WebSocket Communication

**Endpoint:**

```text
ws://127.0.0.1:8000/ws
```

The WebSocket layer provides persistent communication and supports structured real-time events, including:

- `connected`
- `pong`
- `error`
- `new_message`
- `alert`

### 🎧 Audio Processing Pipeline

```text
Audio Recording
      │
      ▼
Encoded Audio Data
      │
      ▼
ADPCM Decoding
      │
      ▼
WAV Conversion
      │
      ▼
Backend Processing
      │
      ▼
Frontend Playback
```

---

## 📂 06. Project Structure

```text
SENTINEL-X/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/
│   │   │       ├── alerts.py
│   │   │       ├── devices.py
│   │   │       └── messages.py
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── websocket_router.py
│   │   └── main.py
│   │
│   ├── tests/
│   └── requirements.txt
│
├── ws/
│   ├── manager.py
│   ├── events.py
│   └── tests/
│
├── hardware/
│   └── ESP32 and LoRa Firmware
│
├── serial_bridge.py
│
├── .github/
│   └── workflows/
│       └── backend-tests.yml
│
└── README.md
```

*The structure illustrates the main logical components; actual paths may vary across the integrated repository.*

---

## 🚀 07. Getting Started

### Prerequisites

- Python 3.12 or compatible version.
- Git.
- ESP32 development environment.
- Required LoRa and peripheral hardware.
- Supabase project credentials.
- Node.js and npm for the frontend.

### 1. Clone the Repository

```bash
git clone https://github.com/VenomStriker859/SENTINEL-X.git
cd SENTINEL-X
```

### 2. Create a Virtual Environment

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt
python -m pip install pytest httpx
```

### 4. Configure Environment Variables

Create a `.env` file using the variable names expected by the backend:

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_key
```

Never upload credentials or private configuration files to GitHub.

### 5. Start the Backend

```bash
python -m uvicorn app.main:app --app-dir backend --reload --host 127.0.0.1 --port 8000
```

| Service | Address |
|---|---|
| Backend | `http://127.0.0.1:8000` |
| Swagger UI | `http://127.0.0.1:8000/docs` |
| ReDoc | `http://127.0.0.1:8000/redoc` |
| WebSocket | `ws://127.0.0.1:8000/ws` |

### 6. Start the Serial Bridge

Configure the receiver's correct COM port and baud rate, then run:

```bash
python serial_bridge.py
```

### 7. Start the Frontend

Navigate to the frontend directory, install its dependencies, and launch the development server:

```bash
npm install
npm run dev
```

---

## 🧪 08. Testing

The backend includes automated tests for API functionality and WebSocket behavior.

**Windows PowerShell**

```powershell
$env:PYTHONPATH = "$PWD\backend;$PWD"
python -m pytest -vv backend\tests ws\tests
```

**Linux / macOS**

```bash
PYTHONPATH="backend:." python -m pytest -vv backend/tests ws/tests
```

The integrated system should also be tested with the hardware, serial bridge, backend, database, and frontend operating together.

---

## ✅ 09. Project Milestones

| Development Area | Status |
|---|---|
| ESP32 Hardware Development | ✅ Complete |
| LoRa Communication | ✅ Complete |
| GPS Integration | ✅ Complete |
| Image Transmission | ✅ Complete |
| Audio Recording & Transmission | ✅ Complete |
| Serial Bridge Integration | ✅ Complete |
| FastAPI Backend | ✅ Complete |
| REST API Development | ✅ Complete |
| WebSocket Integration | ✅ Complete |
| Supabase Integration | ✅ Complete |
| Frontend Integration | ✅ Complete |
| Hardware–Software Integration | ✅ Complete |
| End-to-End System Testing | ✅ Complete |

---

## 🔮 10. Future Possibilities

Technology never stops evolving. Potential enhancements include:

- End-to-end encrypted communication.
- Improved packet acknowledgement and retransmission.
- Advanced device authentication.
- Network fault tolerance.
- Enhanced GPS mapping and visualization.
- Improved audio and image compression.
- Cloud deployment and scalability.
- Advanced analytics and monitoring.

---

## 👥 11. Project Information

| Detail | Description |
|---|---|
| Project | SENTINEL-X |
| Full Name | LoRa-Based Distributed Tactical Communication and Situational Awareness System |
| Domain | IoT, Embedded Systems, Wireless Communication |
| Hardware | ESP32, LoRa, GPS, Camera, Audio |
| Software | Python, FastAPI, WebSockets, Supabase |
| Repository | [VenomStriker859/SENTINEL-X](https://github.com/VenomStriker859/SENTINEL-X) |

---

<br>

<h2 align="center">💙 A SIGNAL RECEIVED. A PROJECT COMPLETED.</h2>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=25&pause=1000&color=00E5FF&center=true&vCenter=true&width=650&height=65&lines=TRANSMISSION+COMPLETE...;ALL+SYSTEMS+CONNECTED+%E2%9C%93;THANK+YOU+FOR+VISITING+%F0%9F%92%99;SEE+YOU+ON+THE+NEXT+MISSION+%F0%9F%9A%80" alt="Animated Thank You Message">
</p>

<p align="center">
  <code>ESP32</code> &nbsp;•&nbsp; <code>LoRa</code> &nbsp;•&nbsp; <code>FastAPI</code> &nbsp;•&nbsp; <code>WebSockets</code>
</p>

<p align="center">
  <b>Made with 💙, curiosity, teamwork, and a lot of debugging.</b>
</p>

<p align="center">
  <sub>📡 SENTINEL-X — End of transmission.</sub>
</p>
