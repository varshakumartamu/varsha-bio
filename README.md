# Varsha Kumar - Bio Website

A simple, elegant bio website with a brown, green, and baby pink theme.

## Adding Your Image

To add your profile image:

1. Place your image file in this folder (same folder as `index.html`)
2. Name it `profile-image.jpg` (or `.png`, `.jpeg`, etc.)
3. Update the `src` attribute in `index.html` if you use a different filename

**Current image path in HTML:**
```html
<img src="profile-image.jpg" alt="Varsha Kumar" id="profile-image">
```

If your image has a different name, simply change `profile-image.jpg` to your filename. For example:
- `myphoto.jpg`
- `profile.png`
- `varsha.jpg`

## Viewing the Website

Simply open `index.html` in your web browser, or use a local server:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if you have http-server installed)
npx http-server
```

Then open `http://localhost:8000` in your browser.

