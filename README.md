# Vue.js Portfolio Template

A modern, responsive portfolio website built with Vue.js 3 and Vite. Perfect for web developers to showcase their projects and skills.

## Features

- ✨ Modern and clean design
- 📱 Fully responsive layout
- 🎨 Beautiful animations and transitions
- 🚀 Fast performance with Vite
- 📋 Contact form with validation
- 🎯 Project showcase with filtering
- 💼 Professional about page
- 🌙 Easy to customize

## Tech Stack

- **Vue.js 3** - Progressive JavaScript framework
- **Vue Router** - Official router for Vue.js
- **Vite** - Next generation frontend tooling
- **CSS3** - Modern styling with flexbox and grid
- **JavaScript ES6+** - Modern JavaScript features

## Getting Started

### Prerequisites

Make sure you have Node.js installed on your system. You can download it from [nodejs.org](https://nodejs.org/).

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

### Development

To start the development server:

```bash
npm run dev
```

This will start the development server at `http://localhost:5173` (or the next available port).

### Building for Production

To build the project for production:

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

To preview the production build locally:

```bash
npm run preview
```

## Customization

### Personal Information

1. **Update personal details** in all components:
   - Replace "Your Name" with your actual name
   - Update contact information in `Contact.vue`
   - Add your social media links in `Footer.vue`

2. **Profile information** in `About.vue`:
   - Update the timeline with your experience
   - Modify skills and proficiency levels
   - Add your interests and hobbies

3. **Projects** in `Projects.vue`:
   - Replace sample projects with your actual projects
   - Update project descriptions, technologies, and links
   - Add project images (replace emoji placeholders)

### Styling

The design uses a cohesive color scheme that you can easily modify:

- **Primary gradient**: `#667eea` to `#764ba2`
- **Background**: `#f5f7fa` to `#c3cfe2`
- **Text colors**: Various shades of gray for hierarchy

To change colors, update the CSS custom properties or gradient values throughout the components.

### Adding New Sections

To add new sections or pages:

1. Create a new component in `src/views/`
2. Add the route in `src/main.js`
3. Update the navigation in `src/components/NavBar.vue`

## Project Structure

```
src/
├── components/
│   ├── NavBar.vue          # Navigation component
│   └── Footer.vue          # Footer component
├── views/
│   ├── Home.vue           # Homepage with hero and featured content
│   ├── About.vue          # About page with experience and skills
│   ├── Projects.vue       # Projects showcase with filtering
│   └── Contact.vue        # Contact form and information
├── App.vue                # Main app component
└── main.js               # App entry point and routing
```

## Deployment

This portfolio can be deployed to various platforms:

### Netlify

1. Build the project: `npm run build`
2. Upload the `dist` folder to Netlify
3. Or connect your Git repository for automatic deployments

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts

### GitHub Pages

1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json scripts: `"deploy": "gh-pages -d dist"`
3. Update `vite.config.js` with your repository name as base
4. Run: `npm run build && npm run deploy`

## Browser Support

This portfolio supports all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the [MIT License](LICENSE).

---

**Note**: Remember to replace all placeholder content with your actual information before deploying your portfolio!
