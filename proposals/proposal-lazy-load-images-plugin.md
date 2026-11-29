# Lazy Load Images Plugin

Adds IntersectionObserver based lazy loading for all <img> tags to improve page load performance and reduce bandwidth usage.

## Target
`lib/plugins/lazyload-plugin.js`

## Code
```javascript
module.exports = {
  name: 'lazyload',
  execute: async (context) => {
    // Ensure we have an HTML file to modify
    if (!context?.files?.['index.html']) {
      return;
    }
    let html = context.files['index.html'];

    // Inject lazy‑load attribute and a placeholder src for all images that don't already have data‑src or loading
    const imgTagRegex = /<img\s+([^>]*?)>/gi;
    html = html.replace(imgTagRegex, (match, attrs) => {
      // Skip if already has data-src or loading attribute
      if (/\b(data-src|loading)\s*=/.test(attrs)) {
        return match;
      }

      // Extract existing src attribute (handles double or single quotes, or unquoted values)
      const srcMatch = attrs.match(/\bsrc\s*=\s*(?:"([^"]*)"|'([^']*)'|([^>\s]+))/i);
      const srcValue = srcMatch ? (srcMatch[1] || srcMatch[2] || srcMatch[3] || '') : '';

      // If no src found, nothing to lazy‑load
      if (!srcValue) {
        return match;
      }

      // Remove original src attribute
      const newAttrs = attrs
        .replace(/\bsrc\s*=\s*(?:"[^"]*"|'[^']*'|[^>\s]+)/i, '')
        .trim()
        .replace(/\s{2}/g, ' '); // collapse multiple spaces

      // Preserve any trailing slash from self‑closing tags
      const selfClosing = /\/\s*$/.test(match) ? ' /' : '';

      // Build new img tag with data-src and loading="lazy"
      return `<img ${newAttrs} data-src="${srcValue}" loading="lazy"${selfClosing}>`;
    });

    // Insert IntersectionObserver script before closing </body> if not already present
    if (!/lazyloadObserverScript/.test(html)) {
      const observerScript = `
<script>
// lazyloadObserverScript
(() => {
  const lazyImages = document.querySelectorAll('img[data-src]');
  if ('IntersectionObserver' in window) {
    const observer = new IntersectionObserver((entries, obs) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const img = entry.target;
          img.src = img.dataset.src;
          img.removeAttribute('data-src');
          obs.unobserve(img);
        }
      });
    });
    lazyImages.forEach(img => observer.observe(img));
  } else {
    // Fallback for older browsers – load all images immediately
    lazyImages.forEach(img => {
      img.src = img.dataset.src;
      img.removeAttribute('data-src');
    });
  }
})();
</script>
`;
      html = html.replace(/<\/body>/i, observerScript + '</body>');
    }

    // Save modified HTML back to context
    context.files['index.html'] = html;
  }
};
```