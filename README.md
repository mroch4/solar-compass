# Solar Compass

Solar Compass is a React and TypeScript application for exploring the Sun’s position and finding north based on the current or selected date and location.

The app uses [SunCalc](https://github.com/mourner/suncalc) for astronomical calculations and Leaflet for map-based location selection.

## Features

- Displays the current position of the Sun
- Calculates sunrise, sunset, and day length
- Shows solar altitude and azimuth
- Provides an interactive compass visualization
- Supports custom coordinates and predefined locations
- Includes a selectable date and time
- Offers a Leaflet-based location map
- Supports English and Polish labels
- Responsive layout with Bootstrap and SCSS

## Live Demo

Visit [Solar Compass](https://mroch4.github.io/SolarCompass/).

## Built With

- React 18
- TypeScript
- SunCalc
- React Leaflet
- Leaflet
- Bootstrap
- SCSS
- Create React App

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/mroch4/solar-compass.git
cd solar-compass
npm install
```

### Start the development server

```bash
npm start
```

The application will be available at `http://localhost:3000`.

### Create a production build

```bash
npm run build
```

### Run tests

```bash
npm test
```

## Deployment

The project can be deployed to GitHub Pages:

```bash
npm run deploy
```

## Project Structure

```text
src/
├── components/   React UI components
├── contexts/     Shared application state
├── helpers/      Solar and formatting calculations
├── hooks/        Custom React hooks
├── labels/       Interface translations
└── styles/       Application styles
```

## License

License information has not been specified for this project.
