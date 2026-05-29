# Digital Clock - Multiple Time Zones

A beautiful, responsive web application that displays the current time in different time zones around the world.

## 🎯 Features

- ✅ **Real-time Updates** - Clock updates every second
- 🌍 **Multiple Time Zones** - Display any time zone from the world
- 🔍 **Search & Add** - Search for any timezone and add it
- 📋 **Quick Presets** - Pre-configured timezone collections
  - 🌍 World Clocks
  - 💼 Business Hours
  - 🏯 Asia
  - 🏰 Europe
  - 🗽 Americas
- 📅 **Date Display** - Shows current date in each timezone
- ⏰ **Time Format** - Toggle between 12-hour and 24-hour format
- 🕐 **UTC Offset** - Display UTC offset for each timezone
- 💾 **Local Storage** - Saves your selected timezones
- 📱 **Responsive Design** - Works perfectly on desktop and mobile
- 🎨 **Modern UI** - Beautiful gradient backgrounds and animations

## 🚀 Quick Start

### Method 1: Direct Open
Simply open `index.html` in your web browser.

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx http-server

# Then visit http://localhost:8000
```

### Method 2: Deploy to GitHub Pages
1. Push files to your GitHub repository
2. Go to Settings → Pages
3. Select main branch as source
4. Your clock will be available at `https://username.github.io/tg-bot/`

## 📁 Files Structure

```
├── index.html      # HTML structure
├── styles.css      # CSS styling and animations
├── script.js       # JavaScript logic
└── README.md       # This file
```

## 🎮 How to Use

### Adding a Timezone
1. Type timezone name in search box (e.g., "Asia/Tokyo", "America/New_York")
2. Press Enter or click "Add" button
3. Timezone card appears instantly with real-time clock

### Using Presets
- Click any preset button to load pre-configured timezones
- Presets: World, Business Hours, Asia, Europe, Americas

### Removing a Timezone
- Hover over a timezone card
- Click the "×" button in top-right corner

### Changing Format
- Toggle "24-Hour Format" checkbox to switch between 12/24 hour format

## 📋 Supported Time Zones

All IANA time zones are supported. Common examples:

**Americas:**
- America/New_York
- America/Los_Angeles
- America/Chicago
- America/Denver
- America/Toronto
- America/Sao_Paulo

**Europe:**
- Europe/London
- Europe/Paris
- Europe/Berlin
- Europe/Moscow
- Europe/Istanbul

**Asia:**
- Asia/Tokyo
- Asia/Hong_Kong
- Asia/Singapore
- Asia/Bangkok
- Asia/Kolkata
- Asia/Dubai

**Australia:**
- Australia/Sydney
- Australia/Melbourne
- Pacific/Auckland

## 💾 Local Storage

The app automatically saves:
- Selected timezones
- Time format preference

Data persists even after closing the browser.

## 🎨 Customization

### Change Colors
Edit `styles.css`:
```css
/* Main gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Card gradient */
background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
```

### Add More Presets
Edit `script.js`:
```javascript
TIMEZONES: {
    mypreset: [
        { name: 'City Name', timezone: 'Continent/City', region: 'region' },
        // Add more...
    ],
}
```

### Adjust Update Interval
In `script.js`, change the interval (currently 1000ms):
```javascript
setInterval(() => this.updateTime(), 1000); // Update every second
```

## 🌐 Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited support

## 📱 Responsive Breakpoints

- **Desktop** (>768px): Grid layout with multiple columns
- **Tablet** (≤768px): 1 column layout
- **Mobile** (≤480px): Optimized single column

## 🔧 Technical Details

### Time Calculation
- Uses `Intl.DateTimeFormat` API for timezone conversion
- No external time libraries needed
- Accurate UTC offset calculation

### Performance
- Efficient DOM updates
- Only updates visible elements
- Minimal CPU usage
- Smooth 60fps animations

### Accessibility
- Semantic HTML structure
- Keyboard navigation support
- High contrast colors
- Screen reader friendly

## 🚀 Deployment Options

### Option 1: GitHub Pages
```bash
git push origin main
# Enable Pages in settings
```

### Option 2: Netlify
```bash
# Drag and drop files or connect GitHub repo
```

### Option 3: Vercel
```bash
# Connect GitHub repo
```

### Option 4: Any Web Server
```bash
# Copy files to web server
scp *.html *.css *.js user@server:/var/www/clock/
```

## 🎓 Learning Resources

- [MDN - Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)
- [IANA Time Zones](https://www.iana.org/time-zones)
- [CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)
- [LocalStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

## 📝 Notes

- Application requires JavaScript enabled
- All timezone calculations are done client-side (no server needed)
- Works perfectly offline after first load
- Timezone data updates with your system settings

## 🤝 Contributing

To add new features:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 🎉 Features Coming Soon

- 🔔 Alarm/reminder feature
- 🌡️ Weather integration
- 📊 Time zone comparison chart
- 🎯 Meeting planner
- 🌙 Dark mode
- 🔊 Sound notifications

---

**Enjoy your Digital Clock! ⏰**

For any issues or feature requests, please open an issue on GitHub.
