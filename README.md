# LinkedIn Lead Extractor

A professional desktop application for extracting LinkedIn profile data with anti-detection features and modern UI.

**Developer:** MegoServe
**Version:** 1.0.0
**Platform:** Windows, macOS, Linux

## 🎯 Features

- ✅ **Real LinkedIn Data Extraction** - Extract actual profile information
- ✅ **Anti-Detection System** - Smart delays to avoid bot detection
- ✅ **Modern UI** - Beautiful Tailwind CSS interface with splash screen
- ✅ **Responsive Table View** - Professional data display
- ✅ **Multiple Authentication** - Credentials or cookie-based login
- ✅ **Export Options** - CSV and Excel export
- ✅ **Apollo.io Integration** - Enhanced contact information
- ✅ **Manual URL Support** - Alternative extraction method

## 📋 Prerequisites for Windows

### Required Software

1. **Node.js** (v16 or higher)

   - Download from: https://nodejs.org/
   - Choose "LTS" version for stability
2. **Google Chrome Browser**

   - Download from: https://www.google.com/chrome/
   - Required for Puppeteer automation
3. **Git** (optional, for cloning)

   - Download from: https://git-scm.com/

### Optional Enhancements

4. **Apollo.io Chrome Extension**
   - Install from Chrome Web Store
   - Provides email/phone contact information
   - Free tier available

## 🚀 Installation Guide (Windows)

### Step 1: Install Node.js

1. Go to https://nodejs.org/
2. Download the **LTS version** (recommended)
3. Run the installer (.msi file)
4. Follow the installation wizard
5. **Important:** Check "Add to PATH" option
6. Restart your computer after installation

### Step 2: Verify Installation

1. Open **Command Prompt** (cmd) or **PowerShell**
2. Run these commands to verify:

```bash
node --version
npm --version
```

3. You should see version numbers (e.g., v18.17.0)

### Step 3: Download Project

**Option A: Download ZIP**

1. Download the project ZIP file
2. Extract to a folder (e.g., `C:\linkedin-lead-extractor`)

**Option B: Clone with Git**

```bash
git clone [repository-url]
cd linkedin-lead-extractor
```

### Step 4: Install Dependencies

1. Open **Command Prompt** or **PowerShell**
2. Navigate to project folder:

```bash
cd C:\path\to\linkedin-lead-extractor
```

3. Install dependencies:

```bash
npm install
```

4. Wait for installation to complete (may take 2-3 minutes)

## ▶️ Running the Application

### Method 1: Development Mode

1. Open Command Prompt in project folder
2. Run the application:

```bash
npm start
```

3. The app will open automatically
4. You'll see a beautiful splash screen, then the main interface

### Method 2: Direct Electron

```bash
npx electron .
```

## � Usage Instructions

### Step 1: Authentication

**Option A: Credentials**

1. Click "Credentials" tab
2. Enter your LinkedIn email and password
3. Click "Login to LinkedIn"

**Option B: Cookies (Recommended)**

1. Click "Cookies" tab
2. Export cookies from your browser using a cookie extension
3. Import the cookies file

### Step 2: Configure Search

1. **Job Title:** Enter target job (e.g., "Software Engineer")
2. **Location:** Enter location (e.g., "New York")
3. **Industry:** Select from dropdown
4. **Number of Leads:** Set how many profiles to extract

### Step 3: Anti-Detection Settings

1. **Profile Delay:** Time between profile visits (5s recommended)
2. **Search Delay:** Time between search pages (7s recommended)
3. **Random Variation:** Enable for human-like timing

### Step 4: Start Extraction

1. Click "Start Extraction"
2. Watch the countdown timers (you can skip if needed)
3. Monitor progress in real-time
4. View results in the responsive table

### Step 5: Export Data

1. Click "Export as CSV" or "Export as Excel"
2. Choose save location
3. Open in Excel or Google Sheets

## 📦 Building Executable (.exe)

### Step 1: Install Electron Builder

```bash
npm install electron-builder --save-dev
```

### Step 2: Update package.json

Add this to your `package.json`:

```json
{
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build": "electron-builder",
    "build-win": "electron-builder --win",
    "dist": "electron-builder --publish=never"
  },
  "build": {
    "appId": "com.majidsaqr.linkedin-lead-extractor",
    "productName": "LinkedIn Lead Extractor",
    "directories": {
      "output": "dist"
    },
    "files": [
      "src/**/*",
      "main.js",
      "package.json"
    ],
    "win": {
      "target": "nsis",
      "icon": "assets/icon.ico"
    },
    "nsis": {
      "oneClick": false,
      "allowToChangeInstallationDirectory": true,
      "createDesktopShortcut": true,
      "createStartMenuShortcut": true
    }
  }
}
```

### Step 3: Create App Icon (Optional)

1. Create `assets` folder in project root
2. Add `icon.ico` file (256x256 pixels recommended)
3. Use online converters to create .ico from .png

### Step 4: Build the Executable

**For Windows:**

```bash
npm run build-win
```

**For All Platforms:**

```bash
npm run build
```

### Step 5: Find Your Executable

1. Check the `dist` folder in your project
2. Look for `LinkedIn Lead Extractor Setup.exe`
3. This is your installer file

## 🎯 Distribution

### Creating Installer

The build process creates:

- **Setup.exe** - Windows installer
- **Portable version** - No installation required
- **Auto-updater ready** - For future updates

### Sharing Your App

1. Share the `Setup.exe` file
2. Users run it to install the app
3. Creates desktop shortcut and start menu entry
4. Uninstaller included automatically

## 🛠️ Troubleshooting

### Common Issues

**1. "node is not recognized"**

- Reinstall Node.js with "Add to PATH" checked
- Restart computer

**2. "npm install fails"**

- Run as Administrator
- Clear npm cache: `npm cache clean --force`

**3. "Chrome not found"**

- Install Google Chrome
- Restart the application

**4. "LinkedIn login fails"**

- Use cookie authentication instead
- Check your internet connection
- Verify LinkedIn credentials

**5. "No profiles found"**

- LinkedIn may have detection measures
- Increase delay settings
- Try manual URL extraction

### Performance Tips

1. **Use SSD storage** for faster performance
2. **Close other browsers** while running
3. **Increase delays** if getting blocked
4. **Use VPN** if needed for different regions

## � Support

**Developer:** Majid Saqr
**Issues:** Check the troubleshooting section above
**Updates:** New versions will include auto-updater

## ⚖️ Legal Notice

- Use responsibly and respect LinkedIn's Terms of Service
- For educational and legitimate business purposes only
- Users are responsible for compliance with applicable laws
- No warranty provided - use at your own risk

## 🎉 Enjoy Your Professional Lead Generation Tool!

Your LinkedIn Lead Extractor is now ready to help you generate high-quality leads efficiently and safely.

---

## 📁 Quick Reference

### File Structure

```
linkedin-lead-extractor/
├── src/
│   ├── main.js              # Main Electron process
│   ├── index.html           # Application UI
│   ├── styles-new.css       # Modern Tailwind styling
│   ├── renderer.js          # Frontend logic
│   ├── linkedin-automation.js # Puppeteer automation
│   └── automation-handler.js # IPC communication
├── assets/
│   └── icon.ico            # Application icon
├── package.json            # Project configuration
└── README.md              # This guide
```

### Key Commands

```bash
# Install dependencies
npm install

# Run development version
npm start

# Build Windows executable
npm run build-win

# Build for all platforms
npm run build
```

### Important Files to Customize

- `package.json` - App metadata and build settings
- `assets/icon.ico` - Application icon
- `src/styles-new.css` - Custom styling
- `main.js` - Electron main process

**Ready to extract leads like a pro!** 🚀
