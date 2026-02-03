# 🌍 Interactive 3D Globe Web App

A visually stunning, fully interactive 3D globe built with **Globe.gl** (based on Three.js). This demo showcases smooth animations, beautiful Earth textures, and engaging interactive features.

## ✨ Features

- **Smooth Rotation** - Drag to rotate the globe in any direction
- **Zoom Control** - Scroll to zoom in/out smoothly
- **Realistic Earth Textures** - High-resolution Blue Marble earth texture with topology bump mapping
- **Atmosphere Glow** - Beautiful atmospheric effect with customizable opacity
- **Cloud Layer** - Semi-transparent animated cloud layer
- **Interactive City Markers** - 20 major cities worldwide with hover information
- **Connection Arcs** - Visual arcs connecting major global cities
- **Day/Night Shader** - Subtle lighting effects based on view angle
- **Auto-Rotation** - Optional continuous rotation (toggle on/off)
- **Responsive Design** - Works on desktop and mobile browsers
- **Demo Controls** - Adjustable rotation speed, globe size, and layer visibility

## 🚀 Quick Start

### Option 1: Open Directly
Simply open `index.html` in any modern web browser:
```bash
# Linux/Mac
open index.html

# Windows
start index.html

# Or directly with browser
firefox index.html
google-chrome index.html
```

### Option 2: Local Server (Recommended)
For the best experience, serve the file through a local HTTP server:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js (npx)
npx serve

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## 🎮 Controls

| Action | Description |
|--------|-------------|
| **Mouse Drag** | Rotate the globe |
| **Scroll Wheel** | Zoom in/out |
| **Hover Markers** | See city name and population |
| **Left Panel** | Adjust settings and toggle features |

### Control Panel Options

- **Pause/Start Rotation** - Toggle automatic globe rotation
- **Reset View** - Return to default front-facing view
- **Rotation Speed Slider** - Control how fast the globe rotates (0-100%)
- **Globe Size Slider** - Scale the globe (50-150% of screen)
- **Atmosphere Glow Checkbox** - Show/hide atmospheric glow effect
- **Cloud Layer Checkbox** - Show/hide cloud layer
- **City Markers Checkbox** - Show/hide all city markers

## 🗺️ Included Cities

The globe displays 20 major global cities:
- Tokyo, Japan
- New York, USA
- London, UK
- Paris, France
- Sydney, Australia
- Dubai, UAE
- Singapore
- Mumbai, India
- São Paulo, Brazil
- Cairo, Egypt
- Moscow, Russia
- Beijing, China
- Los Angeles, USA
- Berlin, Germany
- Toronto, Canada
- Cape Town, South Africa
- Buenos Aires, Argentina
- Bangkok, Thailand
- Istanbul, Turkey
- Jakarta, Indonesia

## 🔧 Technical Details

### Technologies Used

- **Globe.gl** (v2.28.0) - High-level WebGL globe component
- **Three.js** - Underlying 3D graphics engine
- **Vanilla JavaScript** - No framework dependencies
- **CSS3** - Modern styling with backdrop blur effects

### Dependencies (CDN)

All dependencies are loaded via CDN - no installation required:
- `unpkg.com/globe.gl@2.28.0/dist/globe.gl.min.js`

### File Structure

```
3d-globe/
├── index.html          # Main application (standalone)
└── README.md           # This file
```

## 🎨 Customization

### Add More Cities

Edit the `markers` array in the `<script>` section:

```javascript
const markers = [
    {
        name: 'Your City',
        lat: 40.7128,      // Latitude
        lon: -74.0060,     // Longitude
        country: 'Country',
        population: '8.3M',
        color: '#ff6b6b'   // Marker color (any hex color)
    },
    // ... more cities
];
```

### Adjust Appearance

- **Globe texture**: Change `globeImageUrl()` to use a different earth texture
- **Cloud opacity**: Modify `cloudsOpacity()` value (0-1)
- **Atmosphere**: Tweak `atmOpacity()`, `atmAngle()`, `atmTurbulence()`
- **Marker size**: Change `pointRadius` value
- **Arc colors**: Modify `color` property in arcs data

### Different Earth Textures

Globe.gl supports various earth texture URLs:

```javascript
// Blue Marble (default)
.globeImageUrl('//unpkg.com/three-globe/example/img/earth-blue-marble.jpg')

// Dark earth
.globeImageUrl('//unpkg.com/three-globe/example/img/earth-dark.jpg')

// Natural earth
.globeImageUrl('//unpkg.com/three-globe/example/img/earth-natural.jpg')
```

## 🐛 Troubleshooting

**Globe doesn't appear:**
- Check browser console for errors
- Ensure internet connection (CDN resources need to load)
- Try using a local server instead of file:// protocol

**Slow performance:**
- Reduce browser window size
- Disable cloud layer or atmosphere effects
- Check GPU drivers are up to date

**Controls not working:**
- Verify JavaScript is enabled
- Check no browser extensions are blocking scripts
- Try a different browser (Chrome, Firefox, Safari)

## 📱 Browser Compatibility

- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

Requires WebGL support. Most modern browsers have this enabled by default.

## 🎯 Performance Notes

- Globe.gl uses WebGL for hardware-accelerated rendering
- Typical frame rate: 60 FPS on modern hardware
- Memory usage: ~50-100 MB for textures and geometry
- Texture assets load from CDN on first run (cached thereafter)

## 📜 License

This demo uses Globe.gl which is MIT licensed. Earth texture images from NASA Blue Marble collection.

## 🙏 Credits

- **Globe.gl** by Vasco Asturiano - https://github.com/vasturiano/globe.gl
- **Three.js** by Ricardo Cabello (Mr.doob) - https://threejs.org/
- **Earth Textures** - NASA Blue Marble

---

**Enjoy exploring the world in 3D!** 🌎✨

For questions or issues, please refer to the Globe.gl documentation: https://github.com/vasturiano/globe.gl
