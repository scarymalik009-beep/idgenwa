# 🎓 ProID - Student ID Card Generator

A professional, feature-rich Student ID Card Generator web application that creates high-quality, print-ready ID cards for Schools, Colleges, and Universities.

![ProID Screenshot](https://via.placeholder.com/800x400?text=ProID+Student+ID+Card+Generator)

## ✨ Features

### Single ID Generation
- **3 Institution Types**: School, College, University with custom fields
- **Front & Back Design**: Complete ID card with flip preview
- **QR Code Generation**: Auto-generated QR with student info
- **Barcode Generation**: CODE128 barcode for ID number
- **Custom Themes**: 8 color themes for header
- **Background Options**: 9 background styles (solid, gradient, patterns)
- **Photo & Logo Upload**: Support for custom images
- **Multiple Export Formats**: PNG (front/back), PDF

### Bulk ID Generation
- **CSV Upload**: Import multiple students at once
- **Photo Matching**: Automatic matching by roll number
- **Progress Tracking**: Real-time generation progress
- **ZIP Download**: All cards in a single ZIP file
- **PDF Export**: Multi-page PDF with all cards
- **Warning System**: Alerts for missing photos

## 🚀 Quick Start

### Local Development

1. Clone or download the repository
2. Open `index.html` in a web browser
3. That's it! No build step required.

```bash
# Using Python's built-in server
python -m http.server 8080

# Using Node.js http-server
npx http-server

# Using PHP's built-in server
php -S localhost:8080
```

## 📁 Project Structure

```
id-card-generator/
│
├── index.html          # Main application (all-in-one)
├── vercel.json         # Vercel deployment configuration
├── README.md           # This file
└── .gitignore          # Git ignore rules
```

## 🌐 Deploy to Vercel

### Method 1: GitHub Integration (Recommended)

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/id-card-generator.git
   git push -u origin main
   ```

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
   - Leave all settings as default
   - Click "Deploy"

3. **Done!** Your app is live at `https://your-project.vercel.app`

### Method 2: Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   cd id-card-generator
   vercel
   ```

4. Follow the prompts:
   - Set up and deploy? `Y`
   - Which scope? Select your account
   - Link to existing project? `N`
   - Project name? `id-card-generator`
   - Directory? `./`
   - Override settings? `N`

### Method 3: Drag & Drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag and drop your project folder
3. Click "Deploy"

## ⚙️ Vercel Configuration

The `vercel.json` file is already configured for optimal deployment:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "index.html",
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

**What this does:**
- Treats the project as a static site
- Routes all requests to `index.html`
- Adds CORS headers for external resources

## 📋 CSV Format for Bulk Upload

Create a CSV file with these headers:

```csv
name,roll,department,class
Ali Raza,CS-101,Computer Science,BSCS
Ahmed Khan,CS-102,Computer Science,BSCS
Sara Ahmed,EE-201,Electrical Engineering,BSEE
```

### Photo Naming Convention

Photos must be named exactly like the roll number:
- ✅ `CS-101.jpg` (matches roll `CS-101`)
- ✅ `CS-102.png` (matches roll `CS-102`)
- ❌ `cs-101.jpg` (case mismatch)
- ❌ `CS_101.jpg` (underscore instead of dash)

## 🛠️ Technologies Used

- **HTML5** - Structure
- **Tailwind CSS** - Styling (via CDN)
- **Vanilla JavaScript** - Logic
- **html2canvas** - Image capture
- **jsPDF** - PDF generation
- **JSBarcode** - Barcode generation
- **qrcode-generator** - QR code generation
- **PapaParse** - CSV parsing
- **JSZip** - ZIP file creation

## 🔧 Troubleshooting

### Downloads Not Working?

1. **Check Browser Console** (F12 → Console tab)
2. **Disable Ad Blockers** - Some block canvas operations
3. **Try Incognito Mode** - Rules out extension conflicts
4. **Clear Cache** - Hard refresh with Ctrl+Shift+R

### CORS Errors?

All external resources use CDN links with proper CORS headers. If you're hosting your own resources:

1. Add `crossorigin="anonymous"` to image tags
2. Ensure your server sends `Access-Control-Allow-Origin: *`

### Fonts Not Loading?

The app uses Google Fonts (Inter). Ensure:
- Internet connection is available
- Google Fonts isn't blocked by firewall

## 📝 License

MIT License - Feel free to use for personal and commercial projects.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📧 Support

For issues and feature requests, please open a GitHub issue.

---

Made with ❤️ for educational institutions worldwide
