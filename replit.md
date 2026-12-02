# Imported static website

## Preview

Run the **Preview website** workflow. It serves this directory with Python's standard-library HTTP server on `0.0.0.0:5000`; no package installation or secrets are needed.

## Publishing

Static publishing is configured with the project root (`.`) as the public directory. There is no build step. Use Replit's Publish action to make the site live.

The user explicitly requested publishing `index.html` unchanged after being informed that it has no visible page content and its redirect uses a relative `www.google.com` URL. These existing behaviors are not hosting failures. Do not treat the preview as a completed website or silently correct the redirect as part of setup.
