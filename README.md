# Pinterest Magazine

Welcome to the Pinterest Magazine project! This application is designed to showcase a collection of pins and articles in a visually appealing format, inspired by the Pinterest layout.

## Features

- **Responsive Design**: The application is built to be fully responsive, ensuring a great user experience on both desktop and mobile devices.
- **Masonry Layout**: Pins are displayed in a masonry grid, providing an engaging way to browse through content.
- **Infinite Scrolling**: Users can scroll through pins seamlessly, with more content loading as they reach the bottom of the page.
- **Category Exploration**: Users can explore various categories of pins, making it easy to find content that interests them.

## Project Structure

The project is organized as follows:

```
pinterest-magazine
├── src
│   ├── index.tsx          # Entry point of the application
│   ├── components         # Reusable components
│   │   ├── Header.tsx     # Navigation bar and logo
│   │   ├── Footer.tsx     # Copyright and social media links
│   │   ├── PinCard.tsx    # Individual pin representation
│   │   └── MasonryGrid.tsx # Responsive masonry layout
│   ├── pages              # Application pages
│   │   ├── Home.tsx       # Landing page with featured content
│   │   ├── Explore.tsx    # Browse categories of pins
│   │   └── Article.tsx     # Detailed view of a specific article or pin
│   ├── styles             # CSS styles
│   │   ├── globals.css     # Global styles
│   │   └── masonry.css     # Styles for masonry layout
│   ├── hooks              # Custom hooks
│   │   └── useInfiniteScroll.ts # Infinite scrolling functionality
│   ├── lib                # API functions
│   │   └── api.ts         # Fetching pins and articles
│   ├── types              # TypeScript types
│   │   └── index.ts       # Interfaces for pins and articles
│   └── utils              # Utility functions
│       └── format.ts      # Formatting functions
├── public
│   └── robots.txt         # Instructions for web crawlers
├── package.json           # npm configuration
├── tsconfig.json          # TypeScript configuration
├── vite.config.ts         # Vite configuration
└── README.md              # Project documentation
```

## Getting Started

To get started with the project, follow these steps:

1. **Clone the repository**:
   ```
   git clone <repository-url>
   cd pinterest-magazine
   ```

2. **Install dependencies**:
   ```
   npm install
   ```

3. **Run the application**:
   ```
   npm run dev
   ```

4. **Open your browser** and navigate to `http://localhost:3000` to see the application in action.

## Contributing

Contributions are welcome! If you have suggestions for improvements or new features, feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.