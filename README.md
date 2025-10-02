# Geo-Notes

A cross-platform mobile application for location-based note taking, built with React and Capacitor.

## Features

- 📍 **Geo-Location Note Taking**: Add notes with GPS coordinates
- 🗺️ **Interactive Map View**: View all notes on an interactive map powered by Leaflet
- 📝 **Note List View**: Browse all saved notes in a scrollable list
- 💾 **Local Storage**: All notes are saved persistently in browser's local storage
- 📱 **Mobile-First Design**: Responsive UI optimized for mobile devices
- 🔄 **Cross-Platform**: Runs on web, Android, and iOS using Capacitor

## Technology Stack

- **Framework**: Vite + React (functional components, hooks)
- **Cross-Platform**: Capacitor
- **Mapping**: Leaflet with react-leaflet
- **Styling**: Tailwind CSS
- **State Management**: React Context API
- **Icons**: Lucide React
- **Data Persistence**: Custom useLocalStorage hook

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- For mobile development:
  - Android Studio (for Android)
  - Xcode (for iOS, macOS only)

## Installation

1. **Clone and install dependencies**:
```bash
npm install
```

2. **Install Capacitor CLI globally** (if not already installed):
```bash
npm install -g @capacitor/cli
```

3. **Build the web app**:
```bash
npm run build
```

4. **Add mobile platforms** (optional):
```bash
# For Android
npm run cap:add android

# For iOS
npm run cap:add ios
```

## Development

### Web Development
```bash
# Start development server
npm run dev
```
The app will be available at `http://localhost:3000`

### Mobile Development

1. **Sync changes to mobile platforms**:
```bash
npm run cap:sync
```

2. **Open in native IDE**:
```bash
# For Android
npm run cap:open android

# For iOS
npm run cap:open ios
```

## Project Structure

```
src/
├── components/
│   ├── AddNoteButton.jsx      # Floating action button for adding notes
│   ├── MapComponent.jsx       # Interactive map with note markers
│   └── NoteListComponent.jsx  # List view of all notes
├── context/
│   └── GeoNotesContext.jsx    # Global state management for notes
├── hooks/
│   └── useLocalStorage.js     # Custom hook for persistent storage
├── App.jsx                    # Main application component
├── App.css                    # Global styles
└── main.jsx                   # Application entry point
```

## Key Components

### GeoNotesContext
- Manages the global state of all geo-notes
- Provides functions to add, delete, and query notes
- Includes radius filtering functionality

### MapComponent
- Renders interactive map using react-leaflet
- Displays markers for each saved note
- Shows note details in popups when markers are clicked

### AddNoteButton
- Floating action button to create new notes
- Handles geolocation permissions and errors
- Provides modal interface for note creation

### NoteListComponent
- Displays all notes in a scrollable list
- Allows navigation to note locations on the map
- Includes delete functionality for individual notes

## Capacitor Configuration

The app is configured with the following Capacitor settings:
- **App ID**: `com.geonotes.app`
- **Geolocation permissions** for both Android and iOS
- **Network access** for map tiles

## Browser Compatibility

- Chrome/Edge 60+
- Firefox 55+
- Safari 12+
- Mobile browsers with geolocation support

## Permissions

The app requires the following permissions:
- **Location Access**: To capture GPS coordinates for notes
- **Network Access**: To load map tiles from OpenStreetMap

## Storage

All notes are stored locally using the browser's localStorage API. Notes persist between sessions and include:
- Unique ID (UUID)
- Note text
- GPS coordinates (latitude, longitude)
- Timestamp

## Customization

### Map Styling
- Modify `MapComponent.jsx` to change map providers or styling
- Default uses OpenStreetMap tiles

### UI Theming
- Tailwind CSS classes can be customized in component files
- Main color scheme uses blue (`blue-500`, etc.)

### Storage Backend
- Replace `useLocalStorage` hook to use different storage solutions
- Could be extended to use IndexedDB, SQLite, or remote APIs

## Deployment

### Web Deployment
```bash
npm run build
# Deploy the 'dist' folder to your web server
```

### Mobile App Stores
1. Build and sync the project
2. Open in native IDE
3. Follow platform-specific deployment guides
4. Sign and upload to respective app stores

## Troubleshooting

### Location Not Working
- Ensure HTTPS is used (required for geolocation API)
- Check browser/device location permissions
- Verify Capacitor geolocation plugin is properly installed

### Map Not Loading
- Check internet connection for map tiles
- Verify no ad blockers are blocking OpenStreetMap
- Check browser console for network errors

### Build Errors
- Ensure all dependencies are installed: `npm install`
- Clear node_modules and reinstall if needed
- Check Node.js version compatibility

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test thoroughly
4. Submit a pull request

## License

This project is open source and available under the MIT License.