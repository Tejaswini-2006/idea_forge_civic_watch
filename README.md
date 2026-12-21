# CivicWatch 2.0: AI-Powered Civic Grievance & Infrastructure Triage Platform

[![IDEA//FORGE Hackathon](https://img.shields.io/badge/IDEA//FORGE-Track_1:_Civic_Pulse-blue.svg)](https://github.com)
[![Problem Statement](https://img.shields.io/badge/Track_1_PS_2-Transparent_Civic_Grievance_Triage-green.svg)](https://github.com)
[![Target City](https://img.shields.io/badge/City-Mumbai_(BMC)-orange.svg)](https://github.com)
[![AI Engine](https://img.shields.io/badge/Multimodal-Gemini_1.5_Flash-purple.svg)](https://deepmind.google/technologies/gemini/)

> **A transparent, multimodal AI-triaged civic infrastructure platform that replaces opaque municipal complaint black-boxes with public accountability, dynamic SLAs, geospatial clustering, and AI-verified proof of fix.**

---

## 🏛️ Problem Statement & Hackathon Alignment

### The Core Problem in Urban Governance
In major metropolitan hubs like Mumbai, millions of citizens encounter hazardous civic infrastructure daily—collapsed road surfaces, overflowing open manholes, contaminated water mains, and accumulated garbage. Traditional complaint portals suffer from:
1. **High Friction Reporting**: Requiring citizens to guess administrative departments and wards or fill tedious multi-page forms.
2. **The "Opaque Black Hole" Effect**: Complaints vanish into closed municipal ticketing systems with zero public visibility into SLAs or delays.
3. **Ghost Resolutions**: Contractors often mark tickets "Resolved" without actually fixing the defect, breeding public cynicism.
4. **Duplicate Fragmentation**: 20 citizens reporting the same dangerous pothole generate 20 duplicate tickets, diluting municipal priority.

### How CivicWatch 2.0 Solves This (IDEA//FORGE Track 1 PS #2)
CivicWatch transforms civic governance into a transparent public ledger:
- **Zero-Friction Multimodal Reporting**: Citizens snap a photo or record a voice note in **Hindi, Marathi, or English**.
- **Gemini Multimodal AI Triage**: Analyzes visual hazards, assigns severity (1–10), classifies safety risk, detects fraudulent memes/screenshots, and routes directly to the correct Brihanmumbai Municipal Corporation (BMC) department.
- **Geospatial Duplicate Clustering**: Proximity detection automatically clusters reports within 50 meters, turning individual complaints into high-priority community upvotes.
- **Dynamic Severity SLAs & Auto-Escalation**: Strict countdown clocks (24h for critical risks, 72h for medium, 7d for routine). Overdue issues auto-escalate up administrative tiers.
- **AI Proof-of-Fix**: Officers must upload an "After" photo. Gemini visual inspection compares the before/after scenes to guarantee the defect was remediated before allowing closure.
- **One-Click RTI Generator**: Citizens can generate statutory Right to Information applications in English & Marathi with one click for overdue complaints.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph CitizenReporting["1. Citizen Multimodal Reporting (report.html)"]
        A["Citizen snaps photo / video or speaks voice note (EN/HI/MR)"] --> B["GPS / Leaflet Pin-Picker + Mumbai Ward Auto-Detection"]
        B --> C["50m Duplicate Proximity Check"]
        C -->|"Duplicate Found"| C1["Atomic Upvote + Corroborate Existing Ticket"]
        C -->|"New Defect"| D["Gemini Multimodal Analysis Engine"]
        D --> E["Editable 'AI Understood This As...' Preview Card"]
        E --> F["Commit to Public Grievance Ledger"]
    end

    subgraph CoreLedger["2. Immutable Civic Ledger (Firestore)"]
        F --> G[("Firestore Complaints Ledger")]
        G --> H["Severity-Based SLA Engine (24h / 72h / 7d)"]
        H -->|"Breached"| I["Auto-Escalation & OVERDUE Flag"]
    end

    subgraph PublicAccountability["3. Public Oversight & Dashboards (issues.html / index.html)"]
        G --> J["Colour-Coded Leaflet Map (🔴 8-10, 🟠 5-7, 🟢 1-4)"]
        G --> K["Grievance Density Heatmap Layer"]
        G --> L["Ward Scorecard v2 Leaderboard"]
        G --> M["One-Click Statutory RTI Notice Generator (EN / MR)"]
    end

    subgraph OfficerControl["4. Municipal Control & AI Verification (admin.html)"]
        G --> N["Role-Protected Officer Portal (Firebase Auth Guard)"]
        N --> O["Status Workflow: Reported → Acknowledged → In Progress → Resolved"]
        O --> P["Upload 'After' Completion Photo"]
        P --> Q["Gemini Comparative Proof-of-Fix Verification"]
        Q -->|"Verified"| R["Marked Resolved + Public Before/After Comparison"]
        Q -->|"Mismatch"| S["Fix Disputed: Requires On-Site Audit"]
    end
```

---

## 🤖 Multimodal AI Triage Pipeline (`ai.js`)

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as Citizen / User
    participant App as CivicWatch Frontend
    participant Gemini as Gemini 1.5 Flash
    participant DB as Firestore Ledger

    Citizen->>App: Captures photo + speaks Hindi/Marathi voice note
    App->>Gemini: Multimodal payload (Image bytes + Audio base64 + Text)
    Note over Gemini: Analyzes physical defect, severity, hazard risk,<br/>transcribes voice note & evaluates authenticity
    Gemini-->>App: Structured JSON {issueType, severity, risk, suggestedAuthority, transcript, confidence, isLikelyGenuine}
    App->>Citizen: Displays editable "AI Understood This As..." Card
    Citizen->>App: Confirms / corrects category
    App->>DB: Stores Complaint document with aiTriage metadata
```

### Structured Output Schema
```json
{
  "issueType": "Open Manhole",
  "severity": 10,
  "severityReason": "Critical fatal fall hazard for pedestrians and two-wheelers, immediate barricading required.",
  "safetyRisk": "high",
  "suggestedAuthority": "BMC Storm Water Drains & Sewerage Operations",
  "transcript": "येथे उघडी गटार आहे, संध्याकाळी कोणाचाही अपघात होऊ शकतो.",
  "englishTranslation": "There is an open manhole here, anyone could have a fatal accident in the evening.",
  "confidence": 0.94,
  "isLikelyGenuine": true,
  "rejectionReason": ""
}
```

---

## ⏱️ Dynamic SLAs & The Accountability Engine

| Severity Level | Turnaround SLA | Typical Issues | Escalation Path |
| :--- | :--- | :--- | :--- |
| **Critical (8–10)** | **24 Hours** | Open Manholes, Mainline Water Bursts, Live Cables | Ward Jr. Engineer → Asst. Municipal Commissioner |
| **Medium (5–7)** | **72 Hours** | Deep Potholes, Solid Waste Overflow, Choked Sewers | Ward Supervisor → Executive Engineer |
| **Routine (1–4)** | **7 Days** | Broken Lampposts, Faded Signage, Minor Debris | Ward Maintenance Squad |

### Ward Scorecard v2 Composite Index
$$\text{Score} = (\text{Resolution Rate} \times 0.40) + (\text{SLA Compliance} \times 0.35) + (\text{Speed Factor} \times 0.15) - (\text{Dispute Penalty} \times 0.10)$$

---



## 🚀 Quickstart & Setup Guide

### 1. Prerequisites
- Modern browser (Chrome / Edge / Firefox)
- Node.js (v18+) or Python 3 for running a local server (no build step required)

### 2. Run Locally
```bash
# Clone the repository
git clone https://github.com/Tejaswini-2006/idea_forge_civic_watch
cd civicwatch

# Serve static files on port 8080 (Python or Node)
python -m http.server 8080
# or: npx serve -p 8080 .
```
Open **`http://localhost:8080/index.html`** in your browser.

### 3. Quick Demo Links for Evaluation
- **Homepage & Ward Scorecard**: `http://localhost:8080/index.html`
- **Multimodal Report Form (with Pothole Preset)**: `http://localhost:8080/report.html?preset=pothole`
- **Multimodal Report Form (with Manhole Preset)**: `http://localhost:8080/report.html?preset=manhole`
- **Public Grievance Ledger & Heatmap**: `http://localhost:8080/issues.html`
- **Officer Control Panel (Instant Demo Auth)**: `http://localhost:8080/admin.html?demo=true`
- **AI Proof-of-Fix Resolution Modal**: `http://localhost:8080/admin.html?demo=true&triggerProofOfFix=true`
- **Statutory RTI Draft Generator**: `http://localhost:8080/issues.html?openModal=true`

### 4. Optional: Gemini API Configuration
CivicWatch includes built-in intelligent demo heuristics that work 100% offline. To connect live Gemini API calls:
1. Click the **"⚙️ AI Key"** button in the top navigation bar.
2. Enter your Google AI Studio API key and click **Save Key** (saved securely in your browser's `localStorage`).

---

## 📁 Project Structure

```text
idea_forge_civic_watch/
├── index.html          # Homepage & Ward Scorecard v2
├── report.html         # Multimodal citizen reporting form
├── issues.html         # Public grievance ledger, map/heatmap & RTI modal
├── admin-login.html    # Officer authentication page
├── admin.html          # Officer control panel & Proof-of-Fix modal
├── script.js           # Shared app controller
├── report.js           # Reporting & 50m duplicate clustering flow
├── issues.js           # Public ledger & RTI draft generation
├── dashboard.js        # Ward Scorecard v2 aggregation
├── admin.js            # Status transitions & proof-of-fix logic
├── admin-guard.js      # Auth & officer guard for admin.html
├── ai.js               # Gemini multimodal triage + offline demo fallback
├── geo.js              # Mumbai wards & Haversine proximity math
├── utils.js            # Escaping/sanitization helpers
├── seed.js             # Seed utility
├── firebase.js         # Firebase SDK initialization
├── firebase.json       # Hosting (`public: "."`) & rules config
├── firestore.rules     # Cloud Firestore security rules
├── storage.rules       # Firebase Storage security rules
├── .firebaserc         # Firebase CLI project alias
├── .env.example        # Environment configuration template
└── style.css           # Stylesheet
```

---

## 🔒 Security & Configuration Analysis

- **Implemented Controls:**
  - `admin-guard.js` protects `admin.html` and redirects unauthenticated visitors to `admin-login.html`.
  - `utils.js` provides HTML escaping/sanitization helpers.
  - `firestore.rules` enforces schema fields and `description.size() <= 2000` on complaint creation.
  - `storage.rules` restricts uploads under `complaints/` to `< 25 MB` and `image/*`, `audio/*`, or `video/*` MIME types.
  - `GEMINI_API_KEY` is optional; users supply their own key via the in-app modal (stored in `localStorage`) with offline fallback heuristics.
- **Important Production Hardening Findings (Verified in Code):**
  1. **Overly Permissive `firestore.rules`:** Currently allows `allow write: if request.auth != null;` on `/officers/{officerId}` and `allow update, delete: if request.auth != null;` on `/Complaints/{complaintId}` — any authenticated user could self-grant officer privileges or modify complaints. Restrict writes using Firebase Auth **Custom Claims** (`request.auth.token.role == 'officer'`) or read-only admin-managed officer docs.
  2. **Demo / Email Substring Bypasses in `admin-guard.js`:** `?demo=true` activates a demo officer UI, and emails containing `"officer"`, `"gov.in"`, or `"admin"` auto-write officer documents to Firestore. Remove both before production deployment.
  3. **Client-Side Gemini Key:** Calling Gemini directly from the browser exposes any key stored in `localStorage` to XSS/DevTools inspection. Proxy calls through Firebase Cloud Functions in production.

---

## 📈 Feasibility, Scalability & Future Scope

- **Feasibility:** Strong serverless hackathon MVP combining multimodal reporting, Haversine duplicate clustering, SLA tracking, and offline fallback triage with zero build step.
- **Scalability:** Move Gemini calls to Cloud Functions, replace full-collection Firestore reads with geohash/composite-indexed paginated queries, and compute Ward Scorecard aggregates server-side on write triggers.
- **Future Scope:** Strict custom-claim RBAC rules, server-side Gemini triage proxy, automated unit tests for `geo.js` / `ai.js` / SLA math, and real municipal CRM webhooks.

---

## 🤝 Contributing

1. Fork the repository and create a branch (`git checkout -b feature/your-feature`).
2. Never commit real private keys, service-account JSONs, or `.env` files.
3. Review `firestore.rules` and `storage.rules` before submitting changes that touch auth or uploads.

---

## 📄 Repository & License

- **Repository:** https://github.com/Tejaswini-2006/idea_forge_civic_watch
- **License:** No `LICENSE` file is currently present in the repository.
