# Tailwind & Alpine Enhancer

Adds Tailwind CSS and Alpine.js CDN links to index.html and initializes Alpine on script load, giving developers a powerful utility‑first styling system and reactive components without manual edits.

## Target
`lib/plugins/tailwind-alpine-plugin.js`

## Code
```javascript
module.exports = {
  name: 'tailwind-alpine-enhancer',
  execute: async (context) => {
    // Guard against missing context or files object
    if (!context || typeof context.files !== 'object') {
      console.warn('tailwind-alpine-enhancer: Invalid context, skipping.');
      return;
    }

    // Ensure we have an index.html to work on
    const html = context.files['index.html'];
    if (!html) {
      console.warn('tailwind-alpine-enhancer: No index.html found, skipping.');
      return;
    }

    // CDN URLs (latest stable versions)
    const tailwindCdn = 'https://cdn.jsdelivr.net/npm/tailwindcss@3.4.0/dist/tailwind.min.css';
    const alpineCdn = 'https://cdn.jsdelivr.net/npm/alpinejs@3.13.1/dist/cdn.min.js';

    let modified = html;

    // Insert Tailwind CSS before other style sheets in <head>
    if (/<head[\s>]/i.test(modified)) {
      // Avoid duplicate insertion
      if (!/tailwind\.min\.css/.test(modified)) {
        modified = modified.replace(/<head>([\s\S]*?)<\/head>/i, (match, inner) => {
          const linkTag = `<link rel="stylesheet" href="${tailwindCdn}">`;
          // Preserve existing content and keep formatting
          return `<head>\n${linkTag}\n${inner}\n</head>`;
        });
      }
    } else {
      // If <head> is missing, create one at the top of the document
      const linkTag = `<head>\n<link rel="stylesheet" href="${tailwindCdn}">\n</head>\n`;
      modified = linkTag + modified;
    }

    // Insert Alpine.js before closing </body> if not already present
    if (!/alpine\.min\.js/.test(modified)) {
      if (/<\/body>/i.test(modified)) {
        modified = modified.replace(/<\/body>/i, `  <script src="${alpineCdn}"></script>\n</body>`);
      } else {
        // If </body> is missing, append the script at the end
        modified += `\n<script src="${alpineCdn}"></script>`;
      }
    }

    // Save back to context
    context.files['index.html'] = modified;
  }
};
```