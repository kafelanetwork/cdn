# 🌟 Kafela Global CDN

[![GitHub repository](https://img.shields.io/badge/GitHub-Repository-blue.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to the **Kafela Global CDN** repository! This repository serves as a centralized, high-performance Content Delivery Network (CDN) for hosting all static assets across the Kafela ecosystem.

This CDN is designed to distribute a wide variety of assets quickly and reliably, including:
- 🎨 **CSS & Stylesheets** for global UI components.
- ⚡ **JavaScript (JS)** files for shared functionality.
- 🖼️ **Icons & Images** for Islamic topics, categories, and web assets.
- 📄 **JSON Data & API Payloads** for application state and content.
- 📦 **Other static assets** needed across our platforms.

---

## 🚀 How to Use (CDN Integration)

You can integrate these assets into any web project, Astro site, React application, or mobile app by using direct CDN links. We strongly recommend using **jsDelivr** for edge-cached, fast, and globally distributed delivery.

### 🔗 jsDelivr (Recommended for Production)

Use the following URL format to fetch any file via the jsDelivr global CDN:

```html
<!-- For CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/USERNAME/CDN@main/css/FILENAME.css">

<!-- For JavaScript -->
<script src="https://cdn.jsdelivr.net/gh/USERNAME/CDN@main/js/FILENAME.js"></script>

<!-- For Icons/Images -->
<img src="https://cdn.jsdelivr.net/gh/USERNAME/CDN@main/icons/FILENAME.png" alt="Icon">

<!-- For JSON/Data -->
<script>
  fetch('https://cdn.jsdelivr.net/gh/USERNAME/CDN@main/json/FILENAME.json')
    .then(response => response.json())
    .then(data => console.log(data));
</script>
```
> [!NOTE]
> Replace `USERNAME` with your actual GitHub username (e.g., `rokibul` or your organization name) and adjust the folder path based on what asset you are pulling.

---

## 🗂️ Project Structure

To maintain organization as the CDN scales, please adhere to the following folder structure:

```text
CDN/
├── css/        # Global stylesheets and CSS variables
├── js/         # Shared scripts, utilities, and components
├── icons/      # PNG, SVG, and other icon assets
├── images/     # General images, banners, and backgrounds
├── json/       # Static JSON files, data dumps, and API payloads
└── README.md   # Project documentation
```

### 🖼️ Featured: The Icon Directory (`/icons`)
The `/icons` directory currently includes a comprehensive set of premium `.png` assets tailored for Islamic content, such as:
- `quran.png` (Quranic Resources)
- `hadis.png` (Hadith Collections)
- `dua_zikir.png` (Supplications)
- `ramadan.png` (Fasting & Tarawih)
- *And many more...*

---

## 🛠️ Contribution Guidelines

We welcome additions to the Kafela Global CDN! To ensure stability and visual consistency, please follow these guidelines when adding new assets:

1. **Format & Optimization:** 
   - Minify JS and CSS files before uploading to ensure fast delivery.
   - Compress images and icons to reduce file size without losing quality.
   - Ensure `.json` files are properly formatted.
2. **Organization:** Place your files in the correct respective folders (`/css`, `/js`, `/icons`, `/json`, etc.). Create the folders if they don't exist yet.
3. **Naming Convention:** Use `kebab-case` or `snake_case` for file names (e.g., `global-styles.css`, `quran_icon.png`). Avoid spaces or special characters.
4. **Submission:**
   - Fork this repository.
   - Add your new files to the appropriate directory.
   - Submit a Pull Request (PR) describing what you added.

---

## 📄 License

This repository and its assets are provided under the **MIT License**. You are free to use, modify, and distribute these assets in your own Islamic projects!

---
<div align="center">
  <i>Built with ❤️ for the <b>Kafela</b> Community.</i>
</div>
