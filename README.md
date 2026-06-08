# Portfolio Setup

## Steps to Deploy

1. **Create GitHub Repository**
   - Go to https://github.com/new
   - Repository name: `ph4se-vox.github.io`
   - Set as Public
   - Click "Create repository"

2. **Push to GitHub**
   ```bash
   cd portofolio
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/ph4se-vox/ph4se-vox.github.io.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `(root)`
   - Click Save

4. **Your site will be live at**
   https://ph4se-vox.github.io/

## Customization

Edit these files to personalize:
- `index.html` - Main content (name, bio, projects, contact)
- `style.css` - Colors and styling
- `script.js` - Interactions and animations

### Changing Colors
Edit the CSS variables in `style.css`:
```css
:root {
    --accent: #8b5cf6;        /* Main accent color */
    --bg-primary: #0a0a0f;    /* Background */
    /* ... */
}
```

### Adding Projects
Copy a project card block in `index.html` and update:
- Project title
- Description
- Tags
- GitHub link
