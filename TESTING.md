# Local Widget Testing Guide

This directory contains several ways to test the widget locally:

## Method 1: Vite Preview Server (Recommended)
```bash
# Build the project first
npm run build

# Start the preview server
npx vite preview --host

# Visit: http://localhost:4173/
# The main widget will be loaded from the built index.html
```

## Method 2: Simple HTTP Server with Test Page
```bash
# Build the project first
npm run build

# Start a simple HTTP server from the project root
python -m http.server 8000
# OR
npx http-server -p 8000

# Visit: http://localhost:8000/test-simple.html
```

## Method 3: Live Server (VS Code Extension)
1. Install the "Live Server" extension in VS Code
2. Right-click on `test-simple.html`
3. Select "Open with Live Server"

## Test Files Created:
- `test-local.html` - Test page with local assets and detailed info
- `test-simple.html` - Simpler test page for basic HTTP servers

## Current Build Assets:
- CSS: `dist/assets/index-hpi1T96u.css`
- JS: `dist/assets/index-UDbmECQD.js`

## Environment Setup:
Make sure you have a `.env` file with:
```
VITE_API_URL=your-firebase-functions-url
VITE_WIDGET_API_KEY=your-api-key
```

## What to Test:
1. Widget button appears in bottom-right corner
2. Widget opens when clicked
3. Product selection flow works
4. Breadcrumb navigation
5. AI chat (if backend is configured)

## Troubleshooting:
- If you see CORS errors, the widget is trying to make API calls
- Check browser console for any JavaScript errors
- Ensure all assets are loading correctly (check Network tab)