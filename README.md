# A Framework for Histograms of Object Pose Distributions for Robotics

A simple, elegant multi-page website for presenting research projects on robotics, with support for multiple papers and video demonstrations.

## Features

- 📱 Responsive design that works on all devices
- 🎨 Modern gradient styling with purple theme
- 🔗 Interactive link cards for research papers
- 📦 Descriptive project boxes showing deliverables
- 🎥 Video embedding support (YouTube and local files)
- 📄 Multiple project pages with easy navigation
- 💰 Funding acknowledgment section

## Hosting on GitHub Pages

### Setup Instructions

1. **Create a GitHub repository:**
   - Go to GitHub and create a new repository
   - Name it `username.github.io` (for user site) or any name (for project site)
   - Initialize it empty (no README, .gitignore, or license)

2. **Initialize Git and push your code:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Add website files"
   git branch -M main
   git remote add origin https://github.com/username/repository-name.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repository Settings
   - Scroll to "Pages" section
   - Under "Source", select the `main` branch
   - Select root folder (`/`)
   - Click Save

4. **Access your site:**
   - User site: `https://username.github.io/`
   - Project site: `https://username.github.io/repository-name/`

## Customization Guide

### Customize Project Boxes

Each project box shows:
- **Project title** with an emoji icon
- **Deliverable type** (e.g., "Framework & Algorithm", "Software Tools")
- **Description** of what was created

To edit project information in `index.html` or `project2.html`:

```html
<a href="project2.html" class="project-box">
    <h3>🔬 Your Project Title</h3>
    <p class="project-deliverable">What You Created</p>
    <p class="project-description">
        Detailed description of your project deliverables and outcomes.
    </p>
</a>
```

### Add More Projects

To add a third project:
1. Copy `project2.html` to `project3.html`
2. Update the title and content in the new file
3. Add a new project box to the `.project-grid` section in all pages:
```html
<a href="project3.html" class="project-box">
    <h3>⚡ Project 3 Title</h3>
    <p class="project-deliverable">Dataset & Tools</p>
    <p class="project-description">
        Description of what was created in this project.
    </p>
</a>
```

### Add Paper Links

In `index.html` or `project2.html`, find the `.link-grid` section and update the `href` attributes with your paper URLs:

```html
<a href="https://your-paper-url.com/paper1.pdf" class="link-card">
    <h3>📄 Paper 1</h3>
    <p>Description of your paper</p>
</a>
```

### Add Videos

**YouTube Videos:**
1. Get the video ID from YouTube URL (e.g., `dQw4w9WgXcQ` from `youtube.com/watch?v=dQw4w9WgXcQ`)
2. Add an iframe in the videos section:
```html
<iframe 
    src="https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE" 
    title="Video Title" 
    frameborder="0" 
    allowfullscreen>
</iframe>
```

**Local Videos:**
1. Place your video file in the `videos` folder (e.g., `demo.mp4`)
2. Reference it in the video tag: `<source src="videos/demo.mp4" type="video/mp4">`

### Modify Colors

Edit `style.css` to change the color scheme. Main colors:
- Primary gradient: `#667eea` to `#764ba2`
- To change, search and replace these hex codes

### Update Project Descriptions

Edit the text in the `.description` sections in `index.html` or `project2.html`.

### Update Funding Information

Modify the funding text in the `.funding` section with your acknowledgments.

## File Structure

```
webpage/
├── index.html          # Project 1 page
├── project2.html       # Project 2 page
├── style.css           # Stylesheet with all styling
├── README.md           # This file
├── .gitignore          # Git ignore file
└── videos/             # Folder for local video files
```

## Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers

## License

Feel free to use and modify for your research projects.
