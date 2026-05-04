# 🏅 Nobel Prize Winners — University E-Project

A fully responsive, multi-page website profiling five Nobel Prize–winning scientists.
Built with **HTML5**, **CSS3**, and **Vanilla JavaScript** — no frameworks required.

---

## 📁 Project Structure

```
/nobel-project
├── index.html          ← Home page (video banner, welcome, scientists grid)
├── about.html          ← Nobel Prize history & significance
├── scientist1.html     ← Albert Einstein profile
├── scientist2.html     ← Marie Curie profile
├── scientist3.html     ← Alexander Fleming profile
├── scientist4.html     ← Nelson Mandela profile
├── scientist5.html     ← Richard Feynman profile
├── gallery.html        ← Photo gallery, videos, timeline
├── contact.html        ← Contact form & references
│
├── css/
│   └── style.css       ← All styles (mobile-first responsive)
│
├── js/
│   ├── script.js       ← Animations, navbar, gallery, form, etc.
│   └── components.js   ← Shared nav & footer injection
│
├── media/
│   ├── video.mp4       ← REPLACE with your actual intro video
│   └── poster.jpg      ← REPLACE with a video thumbnail (1920×1080)
│
└── downloads/
    ├── book1.pdf       ← REPLACE with actual downloadable book
    └── book2.pdf       ← REPLACE with actual downloadable book
```

---

## 🚀 Getting Started

1. **Open locally** — simply double-click `index.html` in your browser.
2. No server required; all links are relative.
3. For the best experience, use Chrome, Firefox, or Edge (latest versions).

---

## 🎥 Adding Your Video

Replace `media/video.mp4` with your actual MP4 video file.
- Recommended resolution: **1920×1080** (Full HD)
- Keep file size under **20 MB** for fast loading
- Also replace `media/poster.jpg` with a thumbnail for when the video hasn't loaded

---

## 📥 Adding Downloadable Files

Replace the placeholder PDFs in `/downloads/`:
- `book1.pdf` — Book/article about scientist 1
- `book2.pdf` — Book/article about scientist 2

Each scientist page links to these files via the sidebar download panel.
To add unique files per scientist, update the `href` attributes in each scientist HTML file.

---

## ✨ Features

| Feature | Detail |
|---|---|
| 📱 Responsive | Mobile-first, works on all screen sizes |
| 🎞️ Video Banner | Autoplay background video with fallback animation |
| 🎨 Animations | Scroll-reveal, page transitions, counter animations |
| 🗂️ Dropdown Nav | Scientists grouped under a hover dropdown |
| 📥 Downloads | Downloadable files with toast notification |
| 💡 Lightbox | Click gallery images for full-screen view |
| 📬 Contact Form | With validation and success message |
| 🎨 Gold & Navy | Professional color palette with CSS variables |

---

## 🎨 Design System

| Token | Value |
|---|---|
| Primary Gold | `#C9A84C` |
| Navy Dark | `#0A1628` |
| Cream Background | `#FAF7F0` |
| Display Font | Playfair Display |
| Body Font | Source Sans 3 |

---

## 📚 References

All biographical content sourced from:
- [nobelprize.org](https://www.nobelprize.org)
- [Encyclopaedia Britannica](https://www.britannica.com)
- [Wikimedia Commons](https://commons.wikimedia.org) (images — CC / Public Domain)

---

*Created for academic purposes only. University E-Project — Science History Course.*
