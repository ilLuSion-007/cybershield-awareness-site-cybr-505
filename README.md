# CyberShield — Cybersecurity Awareness Site

A static, multi-page cybersecurity awareness website built for **CYBR 505** by **Kanwaljit Singh**.

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Home — stats, key topics, and hero banner |
| `about.html` | About — mission, creator info, tech stack |
| `tips.html` | Security Tips — 10 actionable tips with severity ratings |

## Features

- Consistent navigation across all pages
- Responsive dark-theme design using CSS variables and grid layout
- Freely-licensed banner image (Unsplash)
- Pure HTML & CSS — no JavaScript dependencies

## Deployment

Copy the files to your web server's document root:

```bash
sudo rm -rf /var/www/html/*
sudo cp index.html about.html tips.html style.css /var/www/html/
sudo chown -R www-data:www-data /var/www/html/
```

## License

Created for academic use in CYBR 505.
