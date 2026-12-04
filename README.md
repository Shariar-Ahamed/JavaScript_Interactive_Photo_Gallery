<div align="center">

# 🖼️ Interactive Photo Gallery
<sub><strong>JavaScript DOM Manipulation &amp; Hover Event Showcase</strong> • Coursera Interactivity with JavaScript</sub>

<br />

[![Live Demo](https://img.shields.io/badge/LIVE_PREVIEW-LAUNCH_GALLERY-F7DF1E?style=flat-square&logo=javascript&logoColor=18181B&labelColor=18181B)](https://shariar-ahamed.github.io/JavaScript_Interactive_Photo_Gallery/)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-DOM_Events-F59E0B?style=flat-square&logo=javascript&logoColor=18181B)
![HTML5](https://img.shields.io/badge/HTML5-Markup-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Flexbox_Transitions-0078D7?style=flat-square&logo=css3&logoColor=white)

<br />

<img src="./demo-screenshot.png" alt="Interactive Photo Gallery Live Preview" width="76%" />

</div>

---

## 📖 Overview

**Interactive Photo Gallery** is a lightweight frontend project built with **HTML5**, **CSS3**, and **Vanilla JavaScript** for the *Interactivity with JavaScript* peer-graded assignment (Coursera). Hovering over any landscape thumbnail dynamically updates the central `400×250` preview canvas with the selected photograph and its caption, then smoothly restores the default placeholder state on mouse exit.

---

## ⚡ DOM Event Lifecycle

```mermaid
flowchart LR
    A["Thumbnail Hover\n(onmouseover)"] --> B["upDate(previewPic)"]
    B --> C["Set #image backgroundImage\n& alt text caption"]
    C --> D["Mouse Leave\n(onmouseout)"]
    D --> E["undo()"]
    E --> F["Reset #image canvas\n& default prompt"]
```

### Core Functions (`gallery.js`)
- **`upDate(previewPic)`** — Captures the hovered thumbnail's `src` and `alt` attributes, updates `#image`'s `style.backgroundImage` and `textContent`, and logs the event to the browser console.
- **`undo()`** — Clears the background image (`url('')`) and restores the default prompt text when the pointer leaves a thumbnail.

---

## 🏞️ Included Gallery Items

| # | Caption (`alt`) | Interaction |
| :---: | :--- | :--- |
| **01** | Mountain Lake | Hover preview + `#0078d7` active border highlight |
| **02** | Forest Path | Hover preview + `#0078d7` active border highlight |
| **03** | Desert Dunes | Hover preview + `#0078d7` active border highlight |
| **04** | Ocean Sunset | Hover preview + `#0078d7` active border highlight |

---

## 📁 Project Structure

```text
JavaScript_Interactive_Photo_Gallery/
├── index.html            # Main display stage (#image) & 4 interactive thumbnails
├── styles.css            # Flexbox gallery strip, cover sizing & hover border styles
├── gallery.js            # upDate() and undo() DOM event handlers
├── demo-screenshot.png   # Live interface preview screenshot
└── README.md             # Project documentation
```

---

## 🚀 Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Shariar-Ahamed/JavaScript_Interactive_Photo_Gallery.git
cd JavaScript_Interactive_Photo_Gallery

# 2. Open index.html in any modern web browser
```

---

## 👨‍💻 Author

**Shariar Ahamed**  
💻 GitHub: [@Shariar-Ahamed](https://github.com/Shariar-Ahamed) • 🌐 Live App: [Interactive Photo Gallery](https://shariar-ahamed.github.io/JavaScript_Interactive_Photo_Gallery/)
