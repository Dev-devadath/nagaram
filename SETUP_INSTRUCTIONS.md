# NAGARAM React App - Setup Instructions

## Project Structure

```
nagaram/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── components/         # React components
│   │   ├── ActivatorIcons.js
│   │   ├── AnalysisLegend.js
│   │   ├── Chatbot.js
│   │   ├── LayerControl.js
│   │   ├── LoadingOverlay.js
│   │   ├── MapComponent.js
│   │   ├── Modals.js
│   │   ├── Toolbar.js
│   │   ├── TopBar.js
│   │   └── [corresponding CSS files]
│   ├── services/           # API service layer
│   │   ├── dataCollectionService.js
│   │   ├── gptService.js
│   │   ├── osmService.js
│   │   ├── soilService.js
│   │   └── weatherService.js
│   ├── config/
│   │   └── api.js          # API configuration
│   ├── App.js              # Main app component
│   ├── App.css             # App styles
│   ├── index.js            # React entry point
│   └── index.css           # Global styles
├── package.json            # Dependencies
└── README.md

```

## Installation Steps

### 1. Install Dependencies

```bash
cd nagaram
npm install
```

This will install:

- React & React DOM
- Leaflet & React-Leaflet (mapping)
- Leaflet-draw (drawing tools)
- Turf.js (geospatial analysis)

### 2. Configure OpenAI API Key

Open `src/config/api.js` and add your OpenAI API key:

```javascript
export const OPENAI_API_KEY = "your-api-key-here";
```

**Get your API key from:** https://platform.openai.com/api-keys

### 3. Start Development Server

```bash
npm start
```

The app will open at `http://localhost:3000`

### 4. Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build/` folder.

## Features

### Interactive Map

- Street map and satellite view toggle
- Search by location name or coordinates
- Current location detection
- Drawing tools (polygon, circle, rectangle, etc.)

### AI-Powered Analysis

- Comprehensive area analysis using GPT-4o-mini
- Soil data from OpenEPI API
- Weather data from NASA POWER API
- Land use features from OpenStreetMap

### Chatbot Assistant

- Conversational AI assistant
- Context-aware responses
- Follow-up questions about analysis results

## API Keys Required

1. **OpenAI API Key** (Required)

   - Used for: AI analysis and chatbot
   - Get from: https://platform.openai.com/api-keys
   - Set in: `src/config/api.js`

2. **Other APIs** (No keys required)
   - OpenEPI Soil API (public)
   - NASA POWER API (public)
   - Overpass API / OpenStreetMap (public)

## How to Use

1. **Draw an Area**: Click the toolbar activator (bottom-left) and select a drawing tool
2. **Draw on Map**: Create shapes to define areas for analysis
3. **Analyze**: Click the magic wand icon to start analysis
4. **View Results**: Analysis results appear in the chatbot window
5. **Ask Questions**: Use the chatbot to ask follow-up questions

## Technologies Used

- **React 18**: UI framework
- **Leaflet**: Interactive maps
- **Turf.js**: Geospatial calculations
- **OpenAI GPT-4o-mini**: AI analysis
- **OpenEPI API**: Soil property data
- **NASA POWER API**: Weather data
- **Overpass API**: OpenStreetMap features

## Troubleshooting

### Map not loading

- Check browser console for errors
- Ensure Leaflet CSS is loaded in `public/index.html`

### Analysis not working

- Verify OpenAI API key is set correctly in `src/config/api.js`
- Check browser console for API errors
- Ensure you have internet connection (APIs are external)

### Drawing tools not working

- Make sure Leaflet-draw is properly installed
- Check that drawing toolbar is visible (click bottom-left icon)

## Development

### Available Scripts

- `npm start` - Start development server
- `npm run build` - Create production build
- `npm test` - Run tests
- `npm run eject` - Eject from Create React App (irreversible)

### Component Structure

The app is organized into:

- **Presentational Components**: UI elements (TopBar, Toolbar, etc.)
- **Container Component**: App.js manages state and logic
- **Services**: API calls and data processing
- **Config**: Configuration and constants

### State Management

- Uses React hooks (useState, useRef, useCallback)
- No external state management library needed
- Map instance stored in ref for direct Leaflet access

## License

This project was converted from the original HTML/JS/CSS application.

## Credits

- Map data: OpenStreetMap contributors
- Satellite imagery: Esri
- Base map: CartoDB
- Soil data: OpenEPI
- Weather data: NASA POWER
- AI: OpenAI GPT-4o-mini
