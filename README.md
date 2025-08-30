# Direction-Aware Hover Effect - Next.js Component

A modern, interactive web component that demonstrates a smooth direction-aware hover effect on a grid layout. This project showcases advanced CSS animations and JavaScript mouse tracking techniques.

## 🎯 Overview

This application creates an interactive grid of technology tags with a smooth, animated highlight that follows your mouse movement. The highlight effect smoothly transitions between grid items with different colors, creating an engaging user experience.

### Key Features

- **Smooth Hover Animation**: Colored overlay that follows mouse movement with 0.25s ease transitions
- **Direction-Aware Tracking**: Uses `document.elementFromPoint()` for precise mouse tracking
- **Color-Coded Grid Items**: Each technology tag gets assigned one of 8 predefined colors
- **Responsive Design**: Mobile-friendly layout that adapts to different screen sizes
- **Modern Tech Stack**: Built with Next.js 15, React 19, and modern CSS

## 🛠️ Technology Stack

- **Framework**: Next.js 15.3.1 (App Router)
- **React**: 19.0.0
- **Styling**: CSS with responsive design
- **Fonts**: Geist and Geist Mono (Google Fonts)
- **Build Tool**: Next.js built-in bundler
- **Package Manager**: npm/yarn/pnpm/bun

## 📁 Project Structure

```
component-24/
├── public/                 # Static assets
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
├── src/
│   └── app/
│       ├── favicon.ico
│       ├── globals.css     # Global styles and animations
│       ├── layout.js       # Root layout with font configuration
│       └── page.js         # Main component with hover effect logic
├── package.json
├── package-lock.json
├── next.config.mjs
├── jsconfig.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- **Node.js**: Version 18.17 or later
- **npm**: Version 9 or later (or yarn, pnpm, bun)

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-24
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🎨 How It Works

### Core Functionality

1. **Grid Layout**: The application creates a 2-row grid displaying technology tags
2. **Mouse Tracking**: Uses `document.elementFromPoint()` to detect which grid item is being hovered
3. **Highlight Animation**: A colored overlay smoothly animates to the hovered element
4. **Color Assignment**: Each grid item gets assigned one of 8 predefined colors

### Technical Implementation

- **useRef Hooks**: Manage DOM references for the container and highlight element
- **useEffect**: Set up event listeners and initialize the grid
- **CSS Transitions**: Smooth animations for transform, width, height, and background-color
- **Responsive Design**: Mobile-first approach with media queries

## 🌐 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy

### Other Platforms

#### Netlify

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy the `out` directory** or use Netlify's build settings:
   - Build command: `npm run build`
   - Publish directory: `.next`

#### Railway

1. **Connect your GitHub repository**
2. **Set build command**: `npm run build`
3. **Set start command**: `npm start`

#### DigitalOcean App Platform

1. **Connect your repository**
2. **Set build command**: `npm run build`
3. **Set run command**: `npm start`

#### AWS Amplify

1. **Connect your repository**
2. **Set build settings**:
   ```yaml
   version: 1
   frontend:
     phases:
       preBuild:
         commands:
           - npm ci
       build:
         commands:
           - npm run build
     artifacts:
       baseDirectory: .next
       files:
         - '**/*'
   ```

### Environment Variables

No environment variables are required for this application.

## 📱 Responsive Design

The application is fully responsive:

- **Desktop**: Full grid layout with hover effects
- **Mobile (< 900px)**: Stacked layout with hidden hover effects
- **Touch Devices**: Optimized for touch interactions

## 🎯 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🔧 Customization

### Changing Colors

Modify the `highlightColors` array in `src/app/page.js`:

```javascript
const highlightColors = [
  "#E24E1B", // Orange
  "#4381C1", // Blue
  "#F79824", // Yellow
  "#04A777", // Green
  "#5B8C5A", // Dark Green
  "#2176FF", // Bright Blue
  "#818D92", // Gray
  "#22AAA1", // Teal
];
```

### Adding Grid Items

Modify the JSX in `src/app/page.js` to add or remove grid items:

```jsx
<div className="grid-item">
  <p>( your-technology )</p>
</div>
```

### Styling Changes

Edit `src/app/globals.css` to customize:
- Colors and themes
- Animation timing
- Layout and spacing
- Typography

## 🐛 Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   # Kill the process using port 3000
   lsof -ti:3000 | xargs kill -9
   ```

2. **Build errors**
   ```bash
   # Clear Next.js cache
   rm -rf .next
   npm run build
   ```

3. **Dependency issues**
   ```bash
   # Clear node_modules and reinstall
   rm -rf node_modules package-lock.json
   npm install
   ```

## 📄 License

This project is part of the Codegrid component collection. Check the original repository for licensing information.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues and questions:
- Check the troubleshooting section above
- Review Next.js documentation
- Open an issue in the repository

---

**Built with ❤️ using Next.js and React**
