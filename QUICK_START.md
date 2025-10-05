# Quick Start Guide

## Get Up and Running in 3 Steps

### Step 1: Install Dependencies

```bash
cd nagaram
npm install
```

### Step 2: Add Your OpenAI API Key

Edit `src/config/api.js`:

```javascript
export const OPENAI_API_KEY = "sk-your-key-here";
```

### Step 3: Start the App

```bash
npm start
```

The app opens at **http://localhost:3000**

---

## First Time Using the App?

1. **Click the bottom-left icon** to open drawing tools
2. **Select Polygon** and draw a shape on the map
3. **Click the magic wand icon** to analyze the area
4. **View results** in the chatbot that appears
5. **Ask follow-up questions** using the chatbot

---

## Need Help?

- See `SETUP_INSTRUCTIONS.md` for detailed documentation
- Check `README.md` for feature overview
- OpenAI API keys: https://platform.openai.com/api-keys

---

## Component Overview

```
App.js                  → Main application logic
├── MapComponent        → Leaflet map integration
├── TopBar             → Search and branding
├── LayerControl       → Map layer switching
├── ActivatorIcons     → Toolbar & chatbot toggles
├── Toolbar            → Drawing tools
├── Chatbot            → AI assistant
├── LoadingOverlay     → Loading states
├── AnalysisLegend     → Feature color legend
└── Modals             → Radius & clear confirmations
```

---

## Tech Stack

- **React 18** - UI framework
- **Leaflet** - Interactive maps
- **Turf.js** - Geospatial analysis
- **OpenAI GPT-4o-mini** - AI analysis
- **OpenEPI** - Soil data
- **NASA POWER** - Weather data
- **OpenStreetMap** - Map features

---

**Happy mapping! 🗺️**
