# TradePilot Pro

Lightweight Stock Trader Journal, Risk & Brokerage Toolkit with:
- **English / বাংলা / हिन्दी** multi-language UI
- **Position Sizing & R:R Calculator**
- **Indian Brokerage & Tax Estimator** (Intraday, Delivery, Futures, Options)
- **Automated Trade Journal** with CSV Import/Export & Mindset Analytics
- **Free TradingView Live Ticker Tape & Candlestick Charts**
- **Hybrid Launch**: Static GitHub Pages demo + Tauri v2 Windows/macOS desktop builds

## 1. Quick Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: TradePilot Pro"
git branch -M main
git remote add origin https://github.com/<your-username>/tradepilot-pro.git
git push -u origin main
```

## 2. Enable GitHub Pages (Live Demo)

1. Go to **Settings → Pages → Build and deployment → Source**
2. Select **GitHub Actions**
3. Every push to `main` automatically deploys `./dist/index.html`.

## 3. Enable Tauri Auto-Release (Windows & macOS)

1. Go to **Settings → Actions → General → Workflow permissions**
2. Select **Read and write permissions** and click **Save**.
3. (Recommended before building desktop installers) Add your app icons using:
   ```bash
   npm install
   npx tauri icon path/to/your-1024x1024-logo.png
   ```
4. Push a version tag to trigger Windows (`.exe`/`.msi`) and macOS (`.dmg`) builds:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
