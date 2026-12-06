# Inject Alpine.js for Reactive UI

Adds Alpine.js CDN script to the generated index.html if it's missing, enabling lightweight reactivity without requiring manual inclusion.

## Target
`lib/plugins/inject-alpine-plugin.js`

## Code
```javascript
module.exports = {
  name: 'inject-alpine',
  execute: async (context) => {
    // Guard against malformed context
    if (!context || typeof context !== 'object' || !context.files || typeof context.files !== 'object') {
      return context;
    }

    const indexPath = 'index.html';
    const originalHtml = context.files[indexPath];
    if (typeof originalHtml !== 'string') {
      // No HTML file to modify or not a string
      return context;
    }

    const alpineCdn = '<script src="https://cdn.jsdelivr.net/npm/alpinejs@3/dist/cdn.min.js" defer></script>';

    // Avoid injecting if a script with the same src already exists (case‑insensitive)
    const alreadyPresent = new RegExp(`<script[^>]*src\\s*=\\s*["']https://cdn\\.jsdelivr\\.net/npm/alpinejs@3/dist/cdn\\.min\\.js["'][^>]*>\\s*</script>`, 'i')
      .test(originalHtml);
    if (alreadyPresent) {
      return context;
    }

    let html = originalHtml;

    // Helper to insert before a closing tag preserving indentation
    const insertBeforeTag = (content, tag) => {
      const regex = new RegExp(`(\\s*)</${tag}>`, 'i');
      const match = content.match(regex);
      if (match) {
        const indent = match[1] || '';
        return content.replace(regex, `${indent}${alpineCdn}\n${indent}</${tag}>`);
      }
      return null;
    };

    // Try to insert before </head>, then </body>, else append
    const beforeHead = insertBeforeTag(html, 'head');
    if (beforeHead !== null) {
      html = beforeHead;
    } else {
      const beforeBody = insertBeforeTag(html, 'body');
      if (beforeBody !== null) {
        html = beforeBody;
      } else {
        // Ensure we end with a newline before appending
        html = html.endsWith('\n') ? `${html}${alpineCdn}` : `${html}\n${alpineCdn}`;
      }
    }

    context.files[indexPath] = html;
    return context;
  }
};
```