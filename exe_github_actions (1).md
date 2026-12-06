# راهنمای ساخت فایل `.exe` پرتابل (x86 و 64-bit) با GitHub Actions

برای تبدیل خروجی **ZIP** برنامه به فایل اجرایی ویندوزی (بدون نیاز به نصب)، فایل‌های زیر را در پوشه پروژه قرار دهید و در یک مخزن **GitHub** آپلود کنید. سرورهای گیت‌هاب به‌صورت خودکار فایل `.exe` پرتابل را برای هر دو معماری **32 بیتی (x86)** و **64 بیتی (x64)** می‌سازند.

---

## ۱. فایل `main.js` (در ریشه پروژه)

```javascript
const { app, BrowserWindow } = require('electron');
const path = require('path');

function createWindow() {
  const win = new BrowserWindow({
    width: 1240,
    height: 920,
    autoHideMenuBar: true,
    webPreferences: {
      contextIsolation: true
    }
  });

  win.loadFile(path.join(__dirname, 'screens/statcalc-workbench/StatCalcWorkbench.html'));
}

app.whenReady().then(() => {
  createWindow();
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow();
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
```

---

## ۲. فایل `package.json` (در ریشه پروژه)

```json
{
  "name": "gilan-vetlab-statcalc",
  "version": "1.0.0",
  "description": "آزمایشگاه مرکزی دامپزشکی استان گیلان — محاسبه‌گر میانگین و CV%",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "dist": "electron-builder --win portable --x64 --ia32"
  },
  "devDependencies": {
    "electron": "^31.0.0",
    "electron-builder": "^24.13.3"
  },
  "build": {
    "appId": "ir.ivo.gilan.statcalc",
    "productName": "GilanVetLab-StatCalc",
    "files": [
      "main.js",
      "tailwind.config.js",
      "images/**/*",
      "screens/**/*"
    ],
    "win": {
      "target": [
        {
          "target": "portable",
          "arch": ["x64", "ia32"]
        }
      ]
    }
  }
}
```

---

## ۳. فایل `.github/workflows/build.yml`

```yaml
name: Build Windows Portable EXE

on:
  workflow_dispatch:
  push:
    branches: [ main, master ]

jobs:
  build-windows:
    runs-on: windows-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Build Portable EXE (x64 & x86)
        run: npm run dist

      - name: Upload EXE Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: GilanVetLab-StatCalc-Windows-Portable
          path: dist/*.exe
```

---

## ۴. نحوه دریافت فایل `.exe` از گیت‌هاب

1. یک مخزن (Repository) در **GitHub** بسازید و فایل‌های خروجی ZIP را همراه با سه فایل بالا آپلود (Push) کنید.
2. وارد تب **Actions** در صفحه مخزن شوید.
3. پس از پایان اجرای Workflow (سبز شدن تیک)، روی آن کلیک کنید و از بخش **Artifacts** فایل `GilanVetLab-StatCalc-Windows-Portable` را دانلود کنید.
4. فایل `.exe` داخل آن بدون نیاز به نصب روی ویندوز ۳۲ و ۶۴ بیتی اجرا می‌شود.

