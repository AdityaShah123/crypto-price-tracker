# React Crypto App - Cryptocurrency Tracker

A modern React application for tracking and analyzing cryptocurrency markets in real-time. This project demonstrates frontend development skills with API integration, state management, and responsive UI design.

## Project Overview

A comprehensive cryptocurrency tracking platform featuring:
- **Real-time Price Updates** from multiple sources
- **Market Data Dashboard** with charts and statistics
- **Portfolio Tracking** for personal cryptocurrency holdings
- **Price Alerts** for watched cryptocurrencies
- **Convert Currency** between different cryptocoins
- **Market Analysis** with historical data
- **Responsive Design** optimized for desktop and mobile

## Features Implemented

- Real-time cryptocurrency prices  
- Market cap and trading volume tracking  
- Portfolio management with holdings calculation  
- Price alerts for watched coins  
- Historical price charts (24h, 7d, 30d, 1y)  
- Currency conversion calculator  
- Search and filter functionality  
- Watchlist for favorite cryptocurrencies  
- Mobile responsive design  
- Dark/Light theme toggle  
- Price change indicators (24h, 7d, 30d)  

## Technical Stack

- **Frontend Framework:** React.JS
- **State Management:** Context API / Redux
- **Styling:** Material-UI / Tailwind CSS
- **API Integration:** Axios / Fetch API
- **Charts:** Chart.js / Recharts
- **Hosting:** Netlify
- **Data Source:** CoinGecko API / CoinMarketCap API

## Component Architecture

```
App
├── Header (Navigation)
├── Dashboard
│   ├── PriceCard
│   ├── MarketChart
│   └── TrendingCoins
├── Portfolio
│   ├── HoldingsList
│   └── PerformanceStats
├── Watchlist
│   └── WatchlistItem
└── Alerts
    └── AlertSettings
```

## What I Learned

- React hooks and functional components
- API integration and data fetching
- State management patterns
- Building responsive UI with CSS frameworks
- Chart.js for data visualization
- Real-time data updates
- Error handling in async operations
- Local storage for data persistence
- Component optimization and performance
- User experience design principles

## My Contributions

- Complete React application development
- API integration for cryptocurrency data
- Real-time price update functionality
- Portfolio tracking system
- Chart implementation with historical data
- Responsive UI design
- Local storage implementation
- Alert system development
- Search and filter functionality
- Theme implementation

## Key Components

**PriceCard:** Displays cryptocurrency with current price and 24h change
**MarketChart:** Interactive chart showing historical price trends
**TrendingCoins:** Carousel of trending cryptocurrencies
**Portfolio:** User holdings and performance tracking
**Watchlist:** Saved cryptocurrencies for monitoring

## API Integration

```javascript
// Real-time price fetching
GET /api/simple/price?ids=bitcoin,ethereum&vs_currencies=usd
GET /api/coins/{id}/market_chart?vs_currency=usd&days=30

// Market data
GET /api/global
GET /api/coins
```

## User Experience

- Fast loading with optimized images
- Smooth animations and transitions
- Intuitive navigation
- Real-time data updates without page refresh
- Persistent user preferences
- Mobile-first responsive design

## Real-World Applications

- Personal investment tracking
- Market research tool
- Trading decision support
- Financial education
- News and alert aggregation

## Performance Optimizations

- Lazy loading components
- Memoization of expensive calculations
- Debounced search functionality
- Efficient API call management
- CSS optimization

## Deployment

Live application available at:
[React Crypto App](https://romantic-turing-f6ce49.netlify.app/)

