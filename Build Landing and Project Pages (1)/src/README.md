# Masego Phaloane - Portfolio Website

A modern, dark-themed portfolio website showcasing design projects with orange/red gradient effects.

## Features

- 🎨 Modern dark theme with orange/red gradient accents
- 📱 Fully responsive design
- 🔗 React Router for seamless navigation
- 🖼️ Project gallery with detailed case studies
- 💼 Professional profile and skills showcase
- 📧 Contact information and social links

## Tech Stack

- **React** - UI framework
- **React Router** - Client-side routing
- **Tailwind CSS** - Styling
- **Lucide React** - Icons
- **Vite** - Build tool

## Project Structure

```
├── App.tsx                      # Main app with routing
├── components/
│   ├── LandingPage.tsx         # Home page with hero, profile, and project gallery
│   ├── Project1Page.tsx        # NexusLink project details
│   ├── Project2Page.tsx        # FreshBasket project details
│   ├── Project3Page.tsx        # FreshBasket Mobile App details
│   └── figma/
│       └── ImageWithFallback.tsx
├── styles/
│   └── globals.css             # Global styles and theme
└── vercel.json                 # Vercel configuration

```

## Pages

### Landing Page (`/`)
- Hero section with introduction
- Circular profile photo section
- "My recent work" gallery with 3 project cards
- Left sidebar navigation
- Contact information

### Project Pages
- **Project 1** (`/project-1`): NexusLink - Linking Brands with Content Creators
- **Project 2** (`/project-2`): FreshBasket - Online Grocery Store (Web)
- **Project 3** (`/project-3`): FreshBasket - Mobile Application

Each project page includes:
- Problem statement
- User insights
- Proposed solution
- Design thinking process
- Audit report (where applicable)
- Wireframes
- Interactive prototypes
- Skills and proficiencies showcase

## Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run development server:**
   ```bash
   npm run dev
   ```

3. **Build for production:**
   ```bash
   npm run build
   ```

4. **Preview production build:**
   ```bash
   npm run preview
   ```

## Deployment on Vercel

### Quick Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/your-repo-name)

### Manual Deployment

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo-name.git
   git push -u origin main
   ```

2. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "Import Project"
   - Select your GitHub repository
   - Click "Deploy"

The `vercel.json` file is configured to handle client-side routing, so all routes will work correctly.

## Environment Setup

This project uses Vite and requires no environment variables for basic functionality.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

© 2024 Masego Phaloane. All rights reserved.

## Contact

- **Email**: masego.phaloane@example.com
- **Phone**: +27 76 123 4567
- **LinkedIn**: [Masego Phaloane](https://linkedin.com/in/masegophaloane)
- **Behance**: [Masego Phaloane](https://behance.net/masegophaloane)

---

Built with ❤️ using React and Tailwind CSS
