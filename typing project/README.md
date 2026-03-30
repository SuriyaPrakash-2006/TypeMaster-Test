# TypeMaster - Advanced Typing Speed Test Application

![TypeMaster](https://img.shields.io/badge/TypeMaster-v1.0-blue) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

A real-time, frontend-based typing analytics platform that dynamically evaluates typing speed and accuracy using character-level comparison algorithms and time-based performance computation.

## 🎯 Features

### Core Functionality
- **Real-time WPM Calculation**: Accurate Words Per Minute tracking using the standard formula (1 word = 5 characters)
- **Live Accuracy Tracking**: Instant accuracy percentage updates as you type
- **Error Counting**: Real-time error detection and counting
- **60-Second Timer**: Auto-starts on first keypress, counts down to zero
- **Character-Level Validation**: Immediate visual feedback for every character typed

### Difficulty Levels
- **🌱 Easy**: Simple lowercase words for beginners
- **⚡ Medium**: Mixed-case common phrases
- **🔥 Hard**: Full sentences with punctuation
- **💎 Expert**: Complex code snippets with numbers and special characters

### Visual Design
- **Glassmorphism UI**: Modern frosted glass effect with backdrop blur
- **Animated Gradient Background**: Dynamic multi-color gradient animation
- **Real-time Character Highlighting**: 
  - ✅ Green for correct characters
  - ❌ Red for incorrect characters
- **Micro-animations**: Smooth hover effects and transitions
- **Responsive Design**: Works on all screen sizes

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3 (for local development server) or any HTTP server

### Installation

1. **Clone or download the project files**
   ```bash
   cd /path/to/typing-project
   ```

2. **Start a local server**
   ```bash
   python3 -m http.server 8000
   ```

3. **Open in browser**
   Navigate to: `http://localhost:8000`

### Alternative Servers
- **Node.js**: `npx http-server -p 8000`
- **PHP**: `php -S localhost:8000`
- **VS Code**: Use the Live Server extension

## 📖 How to Use

1. **Select Difficulty**: Click on one of the four difficulty buttons (Easy, Medium, Hard, Expert)
2. **Start Typing**: Click in the input area and start typing the displayed text
3. **Watch Your Stats**: Monitor your WPM, accuracy, and errors in real-time
4. **Complete or Time Out**: Finish the text or wait for the 60-second timer to expire
5. **View Results**: See your final statistics in the game-over modal
6. **Try Again**: Click "Restart" or "Try Again" to start a new test

## 🏗️ Project Structure

```
typing-project/
├── index.html      # Main HTML structure
├── styles.css      # Glassmorphism design system
├── script.js       # Core typing engine logic
└── README.md       # Project documentation
```

## 🧠 Technical Architecture

### HTML Structure
- Semantic markup with unique IDs for all interactive elements
- SEO-optimized meta tags
- Accessibility-friendly structure

### CSS Design System
- **CSS Variables**: Centralized color palette and design tokens
- **Glassmorphism**: `backdrop-filter: blur(20px)` for frosted glass effect
- **Animations**: Keyframe animations for gradient shifts and micro-interactions
- **Responsive Grid**: CSS Grid for flexible layouts
- **Mobile-First**: Media queries for different screen sizes

### JavaScript Modules

#### 1. Text Data Engine
- 10+ sample texts per difficulty level
- Random text selection algorithm
- Difficulty-based text filtering

#### 2. Game State Manager
- Centralized state management
- Variables: current text, typed text, timer, metrics
- State reset functionality

#### 3. Timer System
- 60-second countdown using `setInterval()`
- Auto-start on first keypress
- Auto-stop on completion or timeout

#### 4. Character Validation Engine
- Index-by-index character comparison
- Real-time DOM manipulation
- CSS class application for visual feedback

#### 5. Metrics Calculator
- **WPM Formula**: `(correctCharacters / 5) / (timeElapsed / 60)`
- **Accuracy Formula**: `(correctCharacters / totalTyped) × 100`
- **Error Counter**: Increments on character mismatch

#### 6. Event Handlers
- Input event listener for typing
- Difficulty button click handlers
- Restart button functionality
- Paste prevention

## 📊 Algorithm Details

### WPM Calculation
```javascript
WPM = (Correct Characters / 5) / Time (in minutes)
```
- Standard typing metric: 1 word = 5 characters
- Only correct characters count toward WPM
- Time is converted from seconds to minutes

### Accuracy Calculation
```javascript
Accuracy = (Correct Characters / Total Typed Characters) × 100
```
- Percentage of correctly typed characters
- Updates in real-time with each keystroke

### Character Validation
```javascript
for each character in typed text:
    if typed[i] === original[i]:
        mark as correct (green)
        increment correctChars
    else:
        mark as incorrect (red)
        increment errorCount
```

## 🎨 Design Philosophy

### Glassmorphism
- Semi-transparent backgrounds with blur effects
- Layered depth with subtle borders
- Modern, premium aesthetic

### Color Palette
- Dynamic gradient background (4 colors)
- Success: `#10b981` (green)
- Error: `#ef4444` (red)
- Glass: `rgba(255, 255, 255, 0.1)`

### Typography
- Font: Inter (Google Fonts)
- Monospace: Courier New (for text display)
- Font sizes: Responsive scale from 0.75rem to 3rem

### Animations
- Gradient shift: 15s infinite loop
- Fade-in-up: 0.6s on page load
- Hover effects: 0.3s transitions
- Character highlighting: 0.15s transitions

## 🔧 Customization

### Adding New Texts
Edit `script.js` and add texts to the `textSamples` object:
```javascript
const textSamples = {
    easy: [
        "your new easy text here",
        // ... more texts
    ],
    // ... other difficulties
};
```

### Changing Timer Duration
Modify the `timeRemaining` variable in `script.js`:
```javascript
let timeRemaining = 90; // Change to 90 seconds
```

### Customizing Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --success-color: #your-color;
    --error-color: #your-color;
    /* ... other variables */
}
```

## 🌟 Performance Optimizations

- **Zero Backend Dependency**: Fully client-side execution
- **Lightweight**: No frameworks, pure vanilla JavaScript
- **Efficient DOM Manipulation**: Minimal reflows and repaints
- **Event-Driven**: Updates only when necessary
- **Low Memory Usage**: Simple state management

## 📱 Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ⚠️ IE 11 (limited support, no backdrop-filter)

## 🚀 Deployment

### GitHub Pages
1. Push code to GitHub repository
2. Go to Settings → Pages
3. Select branch and folder
4. Access at `https://username.github.io/repo-name`

### Vercel
```bash
npm i -g vercel
vercel
```

### Netlify
1. Drag and drop project folder to Netlify
2. Or connect GitHub repository
3. Deploy automatically

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ DOM manipulation and event handling
- ✅ Real-time algorithm implementation
- ✅ Performance calculation logic
- ✅ Modern UI/UX design principles
- ✅ Clean frontend architecture
- ✅ Event-driven programming
- ✅ State management
- ✅ Responsive design

## 🔮 Future Enhancements

- [ ] Adaptive AI difficulty based on user performance
- [ ] Typing heatmap visualization
- [ ] Multiplayer race mode
- [ ] User authentication and profiles
- [ ] Leaderboard with Firebase integration
- [ ] Progress tracking dashboard
- [ ] Dark/Light theme toggle
- [ ] Custom text upload feature
- [ ] Keyboard sound effects
- [ ] Export results as PDF/image

## 📄 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

Created as a demonstration of advanced frontend development skills.

## 🙏 Acknowledgments

- Inspired by modern typing platforms like Monkeytype
- Design principles from glassmorphism.com
- Font: Inter by Rasmus Andersson

---

**Built with ❤️ using HTML, CSS, and JavaScript**
