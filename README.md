

<div align="center">

# 🎨 ChromaSnap

### Professional, Client-Side Color Extraction for the Modern Web

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Stable](https://img.shields.io/badge/Status-Stable-brightgreen.svg)](https://github.com/Aliriyaj007/ChromaSnap)
[![JavaScript](https://img.shields.io/badge/JS-Vanilla-blue.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Privacy](https://img.shields.io/badge/Privacy-Local%20Only-success.svg)](https://github.com/Aliriyaj007/ChromaSnap)

**A zero-dependency, privacy-first tool that turns inspiration images into professional color palettes instantly.**

[▶️ Live Demo](https://aliriyaj007.github.io/ChromaSnap/) · [⬇️ Download Source](https://github.com/Aliriyaj007/ChromaSnap/archive/refs/heads/main.zip)

---

</div>

## 🌟 Why ChromaSnap Exists

Designers and developers often need to extract color schemes from photos or artwork. Most existing solutions fall into two categories:

1.  **Cloud-Based Tools:** Require you to upload proprietary assets to a third-party server (privacy risk).
2.  **Basic Color Pickers:** Only give you one pixel at a time, lacking the context of a full palette.

**ChromaSnap** bridges this gap. It runs entirely in your browser using the Canvas API. No data leaves your device. It uses advanced quantization algorithms to generate 2-12 color swatches, complete with accessibility checks and immediate export formats.

It proves its value by simply working faster than any manual workflow.

---

## ⚡ Usable in 60 Seconds

No build steps. No `npm install`. No API keys.

1.  **Download** the single `index.html` file.
2.  **Open** it in Chrome, Firefox, or Safari.
3.  **Drag & Drop** any image (JPG, PNG, WebP).
4.  **Click** any color to copy the HEX code.

That's it. You have a professional palette ready for CSS or Figma.

---

## 🏗️ Architecture & Workflow

ChromaSnap is engineered with a modular, event-driven architecture within a single file to maintain portability without sacrificing structure.

```mermaid
graph LR
    A[User Input] -->|Drag & Drop / Select| B(File Reader API)
    B --> C[Image Object]
    C -->|Draw to Canvas| D[Processing Engine]
    D -->|Pixel Sampling| E[Quantization Algorithm]
    E -->|Sort & Filter| F[Palette State]
    F -->|Apply Adjustments| G[UI Renderer]
    G --> H[Export Formats]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#bbf,stroke:#333,stroke-width:2px
    style H fill:#bfb,stroke:#333,stroke-width:2px
```

### Core Components
*   **Processing Engine:** Handles downsampling and pixel analysis using the Canvas API.
*   **Quantization:** Groups similar colors intelligently to avoid redundant swatches.
*   **State Manager:** Handles locked colors, theme preferences, and history via `localStorage`.
*   **Exporter:** Generates clean CSS variables, JSON objects, or PNG swatches on the fly.

---

## 📦 Installation & Usage

ChromaSnap is designed to be flexible. Use it however you prefer.

### Method 1: Direct Web App (Quickest)
Simply visit the hosted version. No installation required.
👉 [https://aliriyaj007.github.io/ChromaSnap/](https://aliriyaj007.github.io/ChromaSnap/)

### Method 2: Standalone HTML (Offline)
1.  Download `index.html` from the repository.
2.  Save it to your desktop or project folder.
3.  Double-click to run. Works offline.

### Method 3: Embed in Project
Since it has zero dependencies, you can copy the source code directly into your existing web project to add color tools to your admin dashboard.

---

## ✨ Features Comparison

See how ChromaSnap handles the workflow compared to manual methods.

| Feature | Manual Pipette Tool | Cloud Alternatives | **ChromaSnap** |
| :--- | :---: | :---: | :---: |
| **Privacy** | ✅ High | ❌ Low (Server Upload) | ✅ **High (Local Only)** |
| **Speed** | ❌ Slow (Pixel by pixel) | ⚠️ Medium (Network Latency) | ✅ **Instant** |
| **Full Palette** | ❌ No | ✅ Yes | ✅ **Yes** |
| **Accessibility Sim** | ❌ No | ❌ Rare | ✅ **Yes (8 Types)** |
| **Export Formats** | ❌ None | ⚠️ Basic | ✅ **CSS, JSON, PNG, ASE** |
| **Dependencies** | N/A | ❌ Heavy | ✅ **Zero** |

### Advanced Capabilities

*   **Smart Extraction:** Adjust sensitivity to merge similar colors or isolate specific shades.
*   **Live Adjustments:** Tweak saturation and brightness of the generated palette in real-time.
*   **Locking:** Lock specific colors while regenerating the rest of the palette.
*   **Color Blindness Simulator:** Preview how your palette looks to users with Protanopia, Deuteranopia, etc.
*   **Theme System:** Built-in Light, Dark, OLED, and High-Contrast modes.

---

## 🛠️ Development & Contributing

We welcome contributions from the community. This project is vanilla JavaScript, making it easy to jump in.

### Local Setup
```bash
# Clone the repository
git clone https://github.com/Aliriyaj007/ChromaSnap.git

# Navigate into the directory
cd ChromaSnap

# Serve using any static server (e.g., Python 3)
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

### Contribution Guidelines
1.  **Code Style:** Keep the code modular. Use IIFE or standard function blocks to prevent global namespace pollution.
2.  **Performance:** Image processing must remain non-blocking. Optimize Canvas operations.
3.  **Browsers:** Ensure compatibility with modern evergreen browsers (Chrome, Firefox, Safari, Edge).

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author & Contact

**Riyajul Ali**

*   🌐 **GitHub:** [https://github.com/Aliriyaj007](https://github.com/Aliriyaj007)
*   📧 **Email:** [aliriyaj007@protonmail.com](mailto:aliriyaj007@protonmail.com)
*   💼 **LinkedIn:** [linkedin.com/in/Aliriyaj007](https://linkedin.com/in/Aliriyaj007)

---

<div align="center">
  
**If this tool saved you time, consider giving it a ⭐ Star on GitHub!**

Made with ❤️ by Aliriyaj007

</div>
