# <div align="center">GTA VI Landing Page 🎮

<div align="center">

Immerse yourself in the world of Grand Theft Auto VI with this stunning interactive landing page. Experience cinematic scroll-triggered animations, dynamic character reveals, and seamless video integration that brings the GTA VI universe to life in your browser.

---

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?style=flat-square&logo=greensock&logoColor=white)](https://greensock.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.3.2-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## <div align="center"> [🎬 Live Demo](https://gta-vi-landing-page-cyan.vercel.app) / [📹 Showcase Video](https://your-video-link.com)


---

## ✨ Features

- **🎬 Cinematic Scroll Animations** - Smooth scroll-triggered GSAP animations throughout the page
- **🎭 Character Reveals** - Dynamic mask animations and opacity transitions for character introductions
- **🎥 Video Integration** - Scroll-controlled video playback with synchronized audio-visual effects
- **📱 Fully Responsive** - Device-optimized animations and layouts for mobile, tablet, and desktop
- **⚡ Smooth Performance** - Optimized animation timelines and efficient rendering with Vite
- **🎨 Modern Design** - Tailwind CSS utility-first styling with custom color schemes
- **🔊 Immersive Experience** - 9 sequential sections telling the GTA VI story
- **⌨️ Keyboard Navigation** - Accessible scrollbar controls and intuitive navigation

---

## 🛠️ Technology Stack

| Technology | Purpose | Integration |
|-----------|---------|-------------|
| **React 18** | Component architecture and state management | Core UI rendering |
| **GSAP + ScrollTrigger** | Scroll-based animation engine | Animation orchestration |
| **Vite** | Lightning-fast build tool and dev server | Project bundling |
| **Tailwind CSS** | Utility-first CSS framework | Styling and responsive design |
| **React Responsive** | Media query hooks | Device detection and adaptation |

---

## 🎯 Core Components

The application features 9 distinct sections, each with unique animations and content:

| Section | Feature | Animations |
|---------|---------|-----------|
| **NavBar** | Navigation header with logo | Static positioning |
| **Hero** | Landing with mask effects | Complex circular reveals, opacity fades |
| **Jason Section** | Character introduction | Scroll-triggered transforms, image movements |
| **First Video** | Video showcase | Scrub-controlled playback |
| **Lucia Section** | Character introduction | Opacity transitions, scale effects |
| **Second Video** | Video content | Scroll-synchronized playback |
| **PostCard** | Media display | Video integration |
| **Final Section** | Conclusion content | Fade transitions |
| **Outro** | Closing message | Static display |

---

## 📦 Installation

### Prerequisites
- Node.js v16 or higher
- npm or yarn package manager
- Git

### Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Saurabh-git-hub/-landing-page-gta-vi
   cd landing-page-gta-vi
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

---

## 💡 How to Use

### Viewing the Landing Page
1. Open `http://localhost:5173` in your browser
2. Explore the cinematic sections by scrolling
3. Watch animations trigger as you scroll through each section
4. Interact with video sections - videos will play/pause based on your scroll position
5. Share the live link with others to showcase the GTA VI experience

### Customizing Content
1. **Hero Section** - Edit [Hero.jsx](src/sections/Hero.jsx) for title and content
2. **Character Sections** - Modify [Jason.jsx](src/sections/Jason.jsx) and [Lucia.jsx](src/sections/Lucia.jsx)
3. **Video Content** - Update video paths in [FirstVideo.jsx](src/sections/FirstVideo.jsx) and [SecondVideo.jsx](src/sections/SecondVideo.jsx)
4. **Navigation** - Customize links in [NavBar.jsx](src/sections/NavBar.jsx)
5. **Colors & Styling** - Adjust Tailwind classes in component files
6. **Animation Timing** - Fine-tune GSAP animations in `src/App.jsx`

### Testing Responsiveness
1. Open DevTools: `F12` or `Ctrl+Shift+I`
2. Toggle device toolbar: `Ctrl+Shift+M`
3. Test on different screen sizes:
   - Mobile (320px - 768px)
   - Tablet (769px - 1024px)
   - Desktop (1025px+)
4. Verify animations play smoothly on each breakpoint

---

## 🎯 User Journey

```
Landing Page
    ↓
View Navigation Bar
    ↓
Experience Hero Section (Mask Animation)
    ↓
Watch First Video (Scroll-Controlled)
    ↓
Discover Jason's Character
    ↓
View Second Video & Lucia
    ↓
Explore Post Cards
    ↓
View Final Section
    ↓
Read Outro & Call-to-Action
```

## 💻 Available Scripts

```bash
# Development
npm run dev          # Start Vite development server with HMR
npm run dev --host   # Make dev server accessible on network

# Production
npm run build        # Build optimized production bundle
npm run build --watch # Watch for changes and rebuild
npm run preview      # Preview production build locally at http://localhost:4173

# Code Quality
npm run lint         # Run ESLint for code quality checks
npm run lint --fix   # Auto-fix ESLint issues

# Asset Management
npm run extract-ids  # Extract component IDs for debugging
```

---

## 🎬 Animation System

### GSAP Integration

The project uses GSAP with ScrollTrigger plugin for advanced scroll-based animations:

```javascript
// Example animation pattern
gsap.to(element, {
  scrollTrigger: {
    trigger: element,
    start: "top center",
    end: "bottom center",
    scrub: 1,
  },
  opacity: 1,
  y: 0,
  duration: 1,
});
```

### Animation Features

- **Scroll-Triggered Animations** - Elements animate based on scroll position
- **Mask Effects** - Complex circular reveal animations in hero section
- **Video Scrubbing** - Direct control of video playback with scroll
- **Opacity Fades** - Smooth visibility transitions
- **Transform Effects** - Dynamic position, scale, and rotation changes

---

## 📱 Responsive Design

Device-specific optimization ensures smooth performance across all screens:

```
Mobile (≤768px)    → Optimized animations with adjusted mask positions
Tablet (769-1024px) → Balanced performance and visual fidelity  
Desktop (>1024px)  → Full-featured animations with enhanced effects
```

Responsive configurations are managed in `constant/index.js` using the `useMaskSettings` hook.

---

## 📁 Project Structure

```
landing-page-gta-vi/
├── src/
│   ├── App.jsx                 # Main application component
│   ├── main.jsx                # React entry point
│   ├── index.css               # Global styles
│   ├── sections/               # Page sections
│   │   ├── NavBar.jsx
│   │   ├── Hero.jsx
│   │   ├── FirstVideo.jsx
│   │   ├── Jason.jsx
│   │   ├── SecondVideo.jsx
│   │   ├── Lucia.jsx
│   │   ├── PostCard.jsx
│   │   ├── Final.jsx
│   │   ├── Outro.jsx
│   │   └── ComingSoon.jsx
│   └── constant/
│       └── index.js            # Configuration and device settings
├── public/
│   ├── images/                 # Character and scene images
│   ├── videos/                 # GTA VI video content
│   └── fonts/                  # Custom fonts
├── index.html                  # HTML entry point
├── vite.config.js              # Vite configuration
├── tailwind.config.js          # Tailwind CSS configuration
├── eslint.config.js            # ESLint rules
├── package.json
└── README.md
```

---

## 🚀 Deployment

### Deploy to Vercel (Recommended)

1. **Push to GitHub**
   ```bash
   git push origin main
   ```

2. **Connect to Vercel**
   - Visit [vercel.com](https://vercel.com)
   - Import your GitHub repository
   - Vercel auto-detects Vite configuration

3. **Deploy**
   ```
   Vercel automatically deploys on push to main
   ```

### Build for Production

```bash
npm run build      # Creates optimized bundle in dist/
npm run preview    # Preview production build locally
```

---

## 🐛 Troubleshooting

### Animations Not Playing
- Clear browser cache: `Ctrl+Shift+Delete` (Chrome/Edge) or Cmd+Shift+Delete (Mac)
- Verify GSAP and ScrollTrigger plugins are registered in `src/App.jsx`
- Check console for JavaScript errors: `F12` → Console tab
- Verify scrollbar is present (page must be scrollable)
- Try in different browser to isolate the issue

### Videos Not Loading
- Ensure all video files exist in `public/videos/`
- Check video formats are supported (MP4, WebM, OGG)
- Verify file paths in components match exactly (case-sensitive)
- Test video URLs directly in browser address bar
- Check file permissions in the public directory
- Verify video codecs are web-compatible (use ffmpeg if needed)

### Performance Issues
- Disable browser extensions that modify HTML/CSS
- Clear cache and restart dev server: `npm run dev`
- Reduce number of simultaneous animations
- Check network throttling (DevTools > Network tab)
- Profile with DevTools Performance tab
- Disable hardware acceleration test

### Responsive Issues
- Test on actual devices and DevTools device emulation
- Clear browser cache for responsive debugging
- Verify `useMaskSettings` values in `constant/index.js`
- Check viewport meta tag in `index.html`
- Ensure CSS media queries are working: `@media (max-width: 768px)`

### Build Errors
```bash
# Clear all caches
rm -rf node_modules dist .vite

# Reinstall dependencies
npm install

# Verify Node version
node --version  # Should be v16 or higher

# Run build with verbose output
npm run build -- --debug
```

### GSAP Not Initializing
- Check if GSAP is imported: `import gsap from 'gsap'`
- Verify ScrollTrigger is registered: `gsap.registerPlugin(ScrollTrigger)`
- Ensure useGSAP hook is properly initialized
- Check browser console for GSAP error messages
- Update GSAP to latest version: `npm install gsap@latest`

### Module Not Found Errors
```bash
# Clear node_modules
rm -rf node_modules package-lock.json

# Reinstall dependencies
npm install

# Clear Vite cache
rm -rf .vite/

# Restart dev server
npm run dev
```

---

## 🔧 Development Tips

### Debugging Animations
1. **Pause Animations**: Open DevTools → Sources → `gsap.globalTimeline.paused(true)`
2. **Slow Motion**: Set `gsap.globalTimeline.timeScale(0.5)` to slow by 50%
3. **Jump to Specific Time**: Use `gsap.globalTimeline.seek(2)` for 2 seconds
4. **Inspect ScrollTrigger**: Add `scrollTrigger.enable()` or `disable()` for specific triggers

### Testing Responsive Behavior
```javascript
// In console, simulate different screen sizes
window.innerWidth  // Current width
window.innerHeight // Current height

// Force remask settings
// Reload page after changing these in constant/index.js
```

### Performance Profiling
```bash
# Build with source maps for debugging
npm run build -- --sourcemap

# Use Lighthouse for performance audit
# DevTools > Lighthouse > Generate report
```

---

## 🔐 Security & Best Practices

- **Clean Code** - ESLint configured for code quality
- **No External APIs** - Fully self-contained, no backend required
- **Optimized Assets** - Images and videos optimized for web delivery
- **Secure Dependencies** - All packages from trusted npm sources
- **CORS Friendly** - Can be deployed on any hosting platform
- **Privacy First** - No user data collection or tracking

---

## 📊 Component Architecture

### Animation Controllers
- **Hero Controller** - Manages mask position and rotation animations
- **Video Controllers** - Handles scroll-linked video playback
- **Opacity Controller** - Manages element visibility transitions
- **Transform Controller** - Handles scale, rotation, and position changes

### Data Flow
```
App.jsx (Main Coordinator)
├── Registers GSAP Plugins
├── Initializes ScrollTrigger
├── Loads useMaskSettings (device-specific config)
└── Renders Sections in Sequential Order
    └── Each Section → useGSAP → ScrollTrigger
```

---

## ⚡ Performance Optimizations

- **Vite Bundling** - Fast build times with ES module native support
- **Lazy Loading** - Components load as needed during scroll
- **Animation Optimization** - GSAP timelines prevent unnecessary repaints
- **Image Optimization** - Efficient media asset loading with proper formats
- **CSS Utility Framework** - Tailwind reduces CSS bundle size
- **Browser Caching** - Static assets cached for faster subsequent loads
- **Scroll Performance** - Debounced scroll events prevent lag
- **Frame Rate Optimization** - GSAP will-change property reduces jank
- **Memory Management** - Proper cleanup in component unmount

### Bundle Size
- Production Build: ~150-200KB (gzipped)
- JS Bundle: ~100KB
- CSS Bundle: ~20KB
- Media Assets: Optimized separately

---

## 📄 License

This project is open source and available under the **MIT License**.

```
MIT License

Copyright (c) 2024 GTA VI Landing Page Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/Saurabh-git-hub/-landing-page-gta-vi
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/YourFeatureName
   ```

3. **Make Your Changes**
   - Follow the existing code style
   - Test your changes locally
   - Keep commits descriptive

4. **Commit and Push**
   ```bash
   git add .
   git commit -m "Add your descriptive message"
   git push origin feature/YourFeatureName
   ```

5. **Create a Pull Request**
   - Describe your changes clearly
   - Link any related issues
   - Wait for review and feedback

### Code Style Guidelines
- Use functional components with hooks
- Follow ESLint rules
- Add comments for complex animations
- Test responsive design on multiple devices
- Optimize images and videos before adding

---

## 📚 Additional Resources

- [React Documentation](https://react.dev)
- [GSAP Documentation](https://greensock.com/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Vite Guide](https://vitejs.dev/guide/)
- [GTA VI Official Site](https://www.rockstargames.com/gta-vi)

---

<div align="center">

## 👨‍💻 Author

**Saurabh Chauhan**

Full-Stack Developer | React Enthusiast | Animation Specialist

<div align="center">

### Connect With Me

[![Portfolio](https://img.shields.io/badge/Portfolio-000?style=flat-square&logo=vercel&logoColor=white)](https://saurabh-s-w-e.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-000?style=flat-square&logo=github&logoColor=white)](https://github.com/Saurabh-git-hub)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saurabhchauhan2000/)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=flat-square&logo=twitter&logoColor=white)](https://x.com/saurabh_10_12)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:saurabh20002004@gmail.com)

</div>


---

<div align="center">

**⭐ Star this repository if you find it helpful!**

**💖 Share your feedback and suggestions!**

**Made with 💜 for GTA VI fans and animation enthusiasts**


