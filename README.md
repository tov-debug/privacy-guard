# Privacy Guard
An AI tool that checks photos **before they are posted** and warns about personal information.

It lets the user blur those areas and download a safe copy.

Fork of a 4-person hackathon project. Original repo: [link](https://github.com/RaghadTarabeh/queenb-privacy-guard)

## Features
- Checks metadata, text, barcodes, faces and people
- Optional online AI check, only with consent
- Automatic and manual blur
- English, Hebrew and Arabic

## My part
- Blur editor: levels, undo, clear all
- Persistent settings with an anonymous ID, and their translations
  
## Tech
React (Vite), Express, MongoDB (optional), Chrome extension
```
React (client)  ──POST /api/scans (image)──▶  Express (server)
                                               ├─ metadataService  → GPS, device, date
                                               ├─ aiService        → what is SEEN in the photo
                                               ├─ riskService      → risk level + tips
                                               └─ MongoDB (optional) → anonymous risk and category summary
React  ◀──── report (JSON) ───────────────────┘
       → shows warnings, marks areas, blurs, downloads a safe copy
```

## Privacy & Limitations
Photos are not stored in the database. They are sent to OpenAI only with consent.


Detection can miss things. No findings does not mean safe.

## Run it locally
### Manual way
Use [Node.js](https://nodejs.org) 26 as above. Open **two terminals** in VS Code.

**Terminal 1: server**
```bash
cd server
npm install
npm run models:setup
cp .env.example .env      # Windows: copy .env.example .env
npm run dev
```
Check: http://localhost:5000/api/health → `{"status":"ok","visionAvailable":false}`

**Terminal 2: client**
```bash
cd client
npm install
cp .env.example .env      # Windows: copy .env.example .env
npm run dev
```
Open http://localhost:5173

## Use it as a Chrome extension
```bash
cd client
npm run build
```
Then `chrome://extensions` → **Developer mode** → **Load unpacked** → choose `client/dist`.
(The server must be running.)
