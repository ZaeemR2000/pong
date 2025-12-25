Audio Pong

An enhanced Pong game built with HTML, CSS, and JavaScript, featuring keyboard and mouse controls, computer AI difficulty levels, and real-time audio effects using Tone.js.

This project focuses on clean game architecture, modular JavaScript, and interactive gameplay mechanics.


FEATURES
- Classic Pong gameplay
- Audio feedback powered by Tone.js
- Computer-controlled paddle with multiple difficulty levels
- Optional mouse control for paddle movement
- Keyboard controls for both players
- Volume control and mute toggle
- Event-driven game logic
- Modular ES6 class-based design


CONTROLS
W / S        Move left paddle up / down
Up / Down   Move right paddle up / down
R            Reset game
1            Cycle right paddle computer control
2            Toggle left paddle mouse control
M            Toggle mute
N / B        Volume up / down (0–10)


GAME ARCHITECTURE
The project is organized using ES6 modules, separating responsibilities for clarity and maintainability.

Core Classes:
- Game: Manages global game state (size, padding, volume, AI difficulty)
- Ball: Handles movement, collisions, acceleration, and scoring behavior
- Paddle: Controls paddle position, velocity, and collision response
- GameEvent: Event-driven system for tracking collisions, scoring, input toggles, and state changes


PROJECT STRUCTURE
audio-pong/
│
├── index.html
├── pong-styles.css
├── icon.png
│
├── javascript/
│   ├── pong-audio.js
│   ├── pong-classes.js
│   ├── pong-events.js
│   ├── pong-util.js
│   └── pong-index.js
│
└── README.md


AUDIO
Audio effects are implemented using Tone.js.
Sound triggers are tied to game events such as collisions and scoring.
Volume range is 0–10, with a runtime mute toggle.


LEARNING OUTCOMES
- Modular JavaScript with ES6 imports and exports
- Object-oriented game design
- Event-driven architecture
- Collision detection and physics tuning
- Real-time audio integration
- Clean separation of concerns


HOW TO RUN
1. Clone the repository:
   git clone https://github.com/ZaeemR2000/audio-pong.git

2. Open index.html in a browser.
   Best experienced in Chrome or Firefox.


FUTURE IMPROVEMENTS
- Score limit and win screen
- Mobile controls
- Improved AI prediction logic
- Visual effects on collisions
- Multiplayer support