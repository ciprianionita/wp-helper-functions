# WordPress Helper Functions

A lightweight WordPress plugin that bundles common security hardening, performance optimizations, and developer utilities into a single drop-in file.

**Author:** [Ciprian Ionita](http://ciprianionita.com/)

---

## Features

### Security

- **HSTS & upgrade-insecure-requests headers** — enforced automatically when HTTPS is active.
- **Content-Security-Policy** — sets `default-src 'self'` to restrict resource origins.
- **Script nonces** — adds a cryptographic nonce to every `<script>` tag (enqueued and inline) for CSP compliance.
- **WordPress version removal** — strips the generator meta tag from the HTML source.
- **Admin email verification disabled** — suppresses the periodic "please verify your admin email" prompt.
- **Admin bar hidden for non-admins** — only administrators see the toolbar on the frontend.
- **Dashboard access restricted** — non-admin users are redirected to the homepage when trying to access `wp-admin`.

### Performance

- **Emoji removal** — removes emoji scripts, styles, TinyMCE plugin, and DNS prefetch hints.
- **RSS feeds disabled** — removes feed links from `<head>` and returns a friendly message on feed URLs.
- **wp-embed removed** — dequeues the oEmbed script.
- **Block library CSS removed** — dequeues Gutenberg block styles, block theme styles, WooCommerce block styles, and `theme.json` global styles.
- **Comment reply script removed** — deregisters `comment-reply` (useful for non-blog sites).
- **Lazy loading disabled** — turns off the native `loading="lazy"` attribute on images.
- **Async image decoding disabled** — removes the `decoding="async"` attribute.
- **Autoptimize cache auto-clear** — clears the Autoptimize cache when it exceeds 256 MB (requires the Autoptimize plugin).

### Editor

- **Fullscreen mode disabled** — the Gutenberg editor opens in normal mode instead of fullscreen by default.

### Utility Functions & Shortcodes

| Function / Shortcode     | Description                                         |
| ------------------------ | --------------------------------------------------- |
| `wphf_cf_value( $key )`  | Returns the value of a post's custom field.         |
| `wphf_get_current_url()` | Returns the current page URL.                       |
| `[current-year]`         | Shortcode that outputs the current four-digit year. |

### Development Mode

These features are only active when `wp_is_development_mode('all')` returns `true`:

- **Admin bar hidden on frontend** — hides the toolbar via CSS/JS during local development.
- **Five Server live reload** — injects the [Five Server](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) script from `localhost:5500` for automatic browser refresh.

### Maintenance & Coming Soon

- **Maintenance Mode** — shows a simple "Under Maintenance" page to all visitors.
- **Coming Soon Mode** — shows a styled splash page to logged-out visitors while logged-in users can browse normally.

> **Note:** Both modes hook into `get_header`. Only one should be active at a time — comment out the `add_action` call for the mode you don't need.

---

## Installation

1. Clone this repository into your WordPress installation so that the plugin folder lands at  
   `wp-content/plugins/wp-helper-functions/`.
2. Activate **WordPress Helper Functions** from **Plugins → Installed Plugins** in the admin dashboard.

---

## Configuration

There is no settings page. Each feature is toggled by commenting or uncommenting its `add_action` / `add_filter` call in  
`wp-content/plugins/wp-helper-functions/wp-helper-functions.php`.

---

## Requirements

- WordPress 6.0+
- PHP 7.4+
