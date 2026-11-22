# Enhance UX with Loading Overlay and Animate.css

Adds a full‑screen loading overlay, injects Animate.css for smooth transitions, and ensures a viewport meta tag is present. This improves perceived performance and visual polish of generated web apps without altering existing functionality.

## Target
`lib/plugins/enhance-ux-plugin.js`

## Code
```javascript
module.exports = {
  name: 'enhance-ux',
  execute: async (context) => {
    // Guard against missing files object or specific files
    if (!context || typeof context.files !== 'object') return;

    const indexHtml = context.files['index.html'];
    const scriptJs = context.files['script.js'];

    if (typeof indexHtml !== 'string') return;

    // Ensure viewport meta for responsive design
    if (!indexHtml.includes('<meta name="viewport"')) {
      context.files['index.html'] = indexHtml.replace(
        /<head>/i,
        '<head>\n<meta name="viewport" content="width=device-width, initial-scale=1">'
      );
    }

    // Inject Animate.css CDN if not present
    if (!indexHtml.includes('animate.min.css')) {
      const animateLink = '<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css" integrity="sha512-Bc6E5bVYy2JcVd0x3N6G+K9sWkKcVZzJfUO/9WQ5K7A5f+6gX3m6hK5E1wK3e1w4ZxR1kVg+6eZ+z6yZ6P2g==" crossorigin="anonymous" referrerpolicy="no-referrer" />';
      context.files['index.html'] = context.files['index.html'].replace(
        /<head>/i,
        `<head>\n${animateLink}`
      );
    }

    // Add loading overlay container if missing
    if (!indexHtml.includes('id="loading-overlay"')) {
      const overlayDiv = `
<div id="loading-overlay" class="animate__animated animate__fadeOut" style="position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(255,255,255,0.8);display:flex;align-items:center;justify-content:center;z-index:9999;visibility:hidden;">
  <div class="spinner-border text-primary" role="status">
    <span class="visually-hidden">Loading...</span>
  </div>
</div>`;
      context.files['index.html'] = context.files['index.html'].replace(
        /<body>/i,
        `<body>${overlayDiv}`
      );
    }

    // Append helper functions to script.js
    if (typeof scriptJs === 'string') {
      const helperCode = `
// UI Helper Functions
window.showLoading = function() {
  const overlay = document.getElementById("loading-overlay");
  if (overlay) {
    overlay.style.visibility = "visible";
    overlay.classList.remove("animate__fadeOut");
    overlay.classList.add("animate__fadeIn");
  }
};

window.hideLoading = function() {
  const overlay = document.getElementById("loading-overlay");
  if (overlay) {
    overlay.classList.remove("animate__fadeIn");
    overlay.classList.add("animate__fadeOut");
    overlay.addEventListener("animationend", function handler() {
      overlay.style.visibility = "hidden";
      overlay.removeEventListener("animationend", handler);
    });
  }
};
`;
      if (!scriptJs.includes('showLoading')) {
        context.files['script.js'] = scriptJs + '\n' + helperCode;
      }
    }
  }
};
```