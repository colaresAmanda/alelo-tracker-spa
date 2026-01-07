# 💳 Alelo Tracker SPA

A single-page application for tracking shared expenses between Father and Son. Built with vanilla TypeScript, Tailwind CSS (CDN), and IndexedDB for offline-first data persistence.

## ✨ Features

- **Profile Switcher**: Toggle between Father (👨 Blue) and Son (👦 Teal)
- **Transaction Management**: Full CRUD operations (Create, Read, Update, Delete)
- **Dashboard Analytics**: 
  - Total balance calculation from starting limit
  - Monthly spending summary per person
  - Category-based spending distribution charts
- **Data Persistence**: All data stored locally in browser using IndexedDB
- **Export/Import**: Backup and restore data as JSON files
- **Mobile-First Design**: Optimized for mobile devices with large touch targets
- **Desktop Interface**: Two-column layout with sticky sidebar on larger screens
- **Smooth Scrolling**: Optimized scroll behavior and fixed layout issues
- **PWA Ready**: Can be installed on home screen for native-like experience
- **Responsive Animations**: Smooth transitions and hover effects

## 🚀 Deployment to GitHub Pages

### Option 1: Simple Deployment (Recommended)

1. Create a new repository on GitHub named `alelo-tracker-spa`

2. Initialize git and push your code:
```bash
cd /home/colaresamanda/Documents/prototipos/alelo-tracker-spa
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/alelo-tracker-spa.git
git push -u origin main
```

3. Enable GitHub Pages:
   - Go to your repository settings
   - Navigate to "Pages" section
   - Under "Source", select "main" branch
   - Select "/ (root)" folder
   - Click Save

4. Your app will be live at: `https://YOUR_USERNAME.github.io/alelo-tracker-spa/`

### Option 2: Custom Domain

If you want to use a custom domain, add a `CNAME` file:
```bash
echo "your-domain.com" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push
```

## 📱 Local Development

Simply open `index.html` in your browser or use a local server:

```bash
# Python
python -m http.server 8000

# Node.js (if you have http-server installed)
npx http-server

# Or just open the file
open index.html  # macOS
xdg-open index.html  # Linux
```

Then visit: `http://localhost:8000`

## 🏗️ Technical Architecture

- **Frontend**: Vanilla TypeScript with Tailwind CSS (CDN)
- **Data Layer**: IndexedDB for browser-based storage
- **Build**: None required! Pure HTML/CSS/JS
- **Hosting**: GitHub Pages (static hosting)

## 📊 Data Schema

### Transaction
```typescript
{
  id: string;           // Unique identifier
  amount: number;       // Transaction amount in BRL
  category: string;     // food, transport, shopping, etc.
  spender: 'father' | 'son';
  timestamp: number;    // Unix timestamp
  note: string;         // Optional description
}
```

### Settings
```typescript
{
  currentUser: 'father' | 'son';
  startingLimit: number;  // Monthly budget
}
```

## 🎨 Color Scheme

- **Father**: Blue (`#2563EB`)
- **Son**: Teal (`#0D9488`)
- **Background**: Gray shades for neutral palette
- **Accents**: Gradient overlays for modern fintech look

## 📦 Features Checklist

- ✅ User selection (Father/Son toggle)
- ✅ Transaction CRUD operations
- ✅ Dashboard with balance calculation
- ✅ Spending distribution charts
- ✅ Monthly summary comparison
- ✅ Export/Import JSON functionality
- ✅ IndexedDB persistence
- ✅ Mobile-first responsive design
- ✅ PWA manifest for home screen installation
- ✅ Touch-optimized UI
- ✅ Fintech-inspired modern theme

## 🔒 Privacy

All data is stored locally in your browser using IndexedDB. No data is sent to any server. Use the Export function to backup your data periodically.

## 📄 License

MIT License - Feel free to use and modify as needed!
