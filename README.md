# IPO Tracker App

A modern React application for tracking Initial Public Offerings (IPOs) with real-time market data and performance analytics.

## 🚀 Live Demo

**Production URL**: [https://ipo-listings-react.netlify.app/](https://ipo-listings-react.netlify.app/)

Try the live application to explore IPO listings, market data, and interactive features.

## Features

- **Home Dashboard**: Overview of active IPOs and market statistics
- **Market Watch**: Live market indices and recent IPO performance
- **IPO Listings**: Browse all available IPOs with detailed information
- **IPO Details**: Complete timeline, company info, and investment details
- **Responsive Design**: Optimized for both desktop and mobile devices

## Quick Start

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser

3. **Build for Production**
   ```bash
   npm run build
   ```

## Technology Stack

- **React 19** - Frontend framework
- **React Router** - Navigation and routing
- **Tailwind CSS** - Modern styling (via CDN)
- **Dynamic Data** - Real-time market updates

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Timeline.js     # IPO timeline component
│   └── LoadingSpinner.js
├── pages/              # Main application pages
│   ├── HomePage.js     # Landing page with stats
│   ├── MarketWatchPage.js  # Market data and IPO performance
│   ├── IPOListPage.js  # Browse all IPOs
│   └── IPODetailsPage.js   # Individual IPO details
├── services/           # Data management
│   ├── ipoService.js   # IPO data operations
│   └── marketService.js    # Market data operations
└── App.js             # Main application component
```

## Key Features

### Real-time Updates
- Market indices refresh every 10 seconds
- Home statistics update every 30 seconds
- Dynamic price changes and performance indicators

### Mobile-First Design
- Responsive navigation with hamburger menu
- Touch-friendly interface
- Optimized layouts for different screen sizes

### IPO Timeline
- Visual progress tracking for IPO stages
- Desktop horizontal and mobile vertical layouts
- Status indicators for completed/pending steps

## Available Scripts

- `npm start` - Run development server

## Browser Support

Supports all modern browsers including:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request
