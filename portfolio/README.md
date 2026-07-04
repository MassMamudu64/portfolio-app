# Mamudu (Mass) - Personal Portfolio

A modern, responsive personal portfolio website built with React and Tailwind CSS.

## Features

- 🌓 Dark/Light mode toggle
- 📱 Fully responsive design (mobile-first)
- ⚡ Fast performance with Vite
- 🎨 Modern UI with Tailwind CSS
- 🔗 Social media integration
- ✉️ Contact form

## Tech Stack

- **Framework:** React 18
- **Build Tool:** Vite
- **Styling:** Tailwind CSS
- **Icons:** React Icons
- **Deployment:** Vercel-ready

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start development server:
   ```bash
   npm run dev
   ```

4. Build for production:
   ```bash
   npm run build
   ```

5. Preview production build:
   ```bash
   npm run preview
   ```

## Deployment on Vercel

1. Push your code to GitHub
2. Go to [Vercel](https://vercel.com)
3. Import your GitHub repository
4. Vercel will automatically detect the Vite configuration
5. Click Deploy

That's it! Your portfolio will be live on a `*.vercel.app` domain.

## Customization

### Update Content

All content is stored in the `portfolioData` object in `src/App.jsx`. Simply update the values to customize:

- Personal information
- Experience history
- Skills
- Projects
- Social links

### Add Resume

Place your resume PDF file as `public/resume.pdf` to enable the "View Resume" button.

### Theme Colors

Edit `tailwind.config.js` to customize the primary color scheme.

## Project Structure

```
portfolio/
├── public/
│   └── resume.pdf          # Your resume file
├── src/
│   ├── App.jsx             # Main application component with all content
│   ├── main.jsx            # Entry point
│   └── index.css           # Global styles with Tailwind
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── README.md
```

## License

MIT License - feel free to use this template for your own portfolio!
