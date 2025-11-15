# UW Papers Analysis - Frontend

Interactive web interface for exploring University of Washington research papers using AI.

## 🎯 Overview

This is a single-page application (SPA) that provides a chat interface for querying research paper data. It communicates with the backend API to:
- Process natural language queries
- Display AI-generated visualizations
- Show interactive charts using Vega-Lite

## ✨ Features

- **💬 Chat Interface**: Natural language interaction
- **📊 Interactive Visualizations**: Bar charts, line charts, tables
- **🎨 Modern UI**: Gradient design with smooth animations
- **📱 Responsive**: Works on desktop and mobile
- **🚀 Zero Build**: Pure HTML/CSS/JavaScript - no build step required

## 🚀 Quick Start

### Option 1: Open Directly (Simplest)

1. Make sure the backend is running at `http://localhost:8000`
2. Open `index.html` in your browser

### Option 2: Serve with Python

```bash
# Python 3
python -m http.server 3000

# Then visit: http://localhost:3000
```

### Option 3: Serve with Node.js

```bash
npx http-server -p 3000

# Then visit: http://localhost:3000
```

### Option 4: Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to Settings → Pages
3. Select branch and folder
4. Your site will be live at `https://yourusername.github.io/repo-name/`

**Important**: Update the `API_URL` in `index.html` to point to your deployed backend.

## ⚙️ Configuration

### Backend API URL

Edit `index.html` around line 307:

```javascript
// For local development
const API_URL = 'http://localhost:8000';

// For production (update with your backend URL)
// const API_URL = 'https://your-backend-domain.com';
```

## 📸 Screenshots

### Chat Interface
The left panel shows conversation history with the AI assistant.

### Visualization Panel
The right panel displays interactive Vega-Lite charts that update based on your queries.

## 💡 Example Queries

Try these questions:

- "Show me the number of papers by field"
- "Show me papers by year"
- "What are the top cited papers?"
- "Show me papers by document type"
- "Show me computer science papers from 2015 to 2020"

## 🛠️ Technologies

- **Pure HTML/CSS/JavaScript** - No framework required
- **Vega-Lite v5** - Declarative visualization
- **Vega v5** - Visualization runtime
- **Vega-Embed v6** - Integration library

All libraries loaded from CDN - no installation needed.

## 📁 Project Structure

```
project2-frontend/
├── index.html          # Main application file
└── README.md           # This file
```

## 🎨 Customization

### Change Colors

Edit the CSS in `index.html`:

```css
/* Main gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Change to your colors */
background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
```

### Modify Layout

The layout uses CSS Flexbox:
- Chat section: `flex: 1` (40% width)
- Visualization section: `flex: 1.5` (60% width)

Adjust these ratios in the CSS.

## 🔌 API Integration

The frontend expects the following API endpoint:

### `POST /chat`

**Request:**
```json
{
  "message": "Show me papers by field",
  "session_id": "web_user"
}
```

**Response:**
```json
{
  "message": "Here's your visualization...",
  "visualization": {
    "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
    "data": {"values": [...]},
    "mark": "bar",
    ...
  },
  "data_summary": {
    "rows": 15,
    "columns": ["Field_Name", "count"]
  },
  "error": null
}
```

## 🐛 Troubleshooting

### "Failed to connect to server"

**Issue**: Cannot reach backend API

**Solutions**:
1. Check backend is running: `curl http://localhost:8000/health`
2. Verify CORS is enabled on backend
3. Check `API_URL` matches backend address
4. Open browser DevTools Console for errors

### Visualizations not rendering

**Issue**: Vega-Lite not loading

**Solutions**:
1. Check internet connection (CDN libraries)
2. Look for errors in browser Console
3. Verify JSON response from backend is valid Vega-Lite spec

### Example buttons not working

**Issue**: JavaScript errors

**Solutions**:
1. Open DevTools Console
2. Verify `sendExample()` function is defined
3. Check for syntax errors in `<script>` tag

## 🚀 Deployment

### GitHub Pages

```bash
# 1. Push to GitHub
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/uw-papers-frontend.git
git push -u origin main

# 2. Enable GitHub Pages in repo settings
# 3. Update API_URL in index.html to production backend
```

### Netlify

```bash
# 1. Install Netlify CLI
npm install -g netlify-cli

# 2. Deploy
netlify deploy --dir=. --prod
```

### Vercel

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Deploy
vercel --prod
```

## 🔐 Security Notes

- All data validation happens on the backend
- Frontend only sends user messages (no SQL injection risk)
- CORS must be properly configured on backend

## 📝 Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

Requires modern JavaScript (ES6+) support.

## 🤝 Contributing

This is an academic project for the University of Washington.

## 📄 License

Educational use only.

---

**Need the backend?** Check out the [backend repository](../project2-backend) for the API server.
