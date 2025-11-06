# Google Authentication Login Page

## Quick Start

### Option 1: Using Python (Recommended)
If you have Python installed, run:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open: `http://localhost:8000`

### Option 2: Using Node.js
If you have Node.js installed, run:
```bash
npx http-server -p 8000
```

Then open: `http://localhost:8000`

### Option 3: Using VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Configuration

Make sure your Google OAuth Client ID is set in `index.html` (line 272).

## Troubleshooting

If you get OAuth errors:
1. Make sure `http://localhost:8000` (or your port) is added to "Authorized JavaScript origins" in Google Cloud Console
2. Make sure your email is added as a test user in OAuth consent screen
3. Make sure you're accessing via `http://localhost` and not `file://`

