# 3D Cube Gravity Matrix

An interactive 3D visualization featuring a suspended grid of cubes with physics-based gravity simulation and smooth animations.

## Features

### Visual Design
- **Gray Void Space**: Clean 3D environment with no visible ground plane
- **5×5 Cube Grid**: 25 identical white cubes (28mm each) arranged in a perfect suspended matrix
- **Precise Spacing**: 42mm spacing on both X and Z axes
- **Soft Lighting**: Global illumination with ambient occlusion on cube faces

### Interactive Mechanics

#### Gravity Core Selection
- **Click/Tap** any cube to designate it as the gravity core
- Selected cube remains fixed in space with aligned local axes
- **Haptic Feedback**: 0.15-second vibration on mobile devices when cube is activated
- Visual highlight shows the active gravity core

#### Gravity Mode
- **Drag** to rotate or tilt the entire space
- Remaining 24 cubes dynamically attracted to the gravity core
- **Physics Constraints**:
  - No cube intersection or overlap
  - Minimum spacing preserved at all times
  - Smooth damping for realistic motion
  - Eased velocity transitions

#### Reset Animation
- **Release** input to disable gravity core
- All 25 cubes automatically return to original 5×5 grid formation
- **Duration**: 0.6-second smooth transition
- Uniform keyframes across all cubes
- Zero collision or overlap during animation

#### Matrix Flip Sequence
- After grid restoration, entire matrix rotates 180° around Y-axis
- Rotation centered on geometric midpoint of the grid
- Preserves 28mm cube size and 42mm spacing
- Smooth cubic easing for professional animation

### Final Visual State
- **Gradient Background**: Smooth vertical gradient (dark blue theme)
- **Colorful Cubes**: Each of 25 cubes displays a unique distinct hue
- **Soft Glow**: Self-illumination effect without dimension changes
- Original spacing and structure maintained

## Technical Implementation

### Technology Stack
- **Three.js**: 3D rendering and scene management
- **WebGL**: Hardware-accelerated graphics
- **Vanilla JavaScript**: Core interaction logic

### Key Components
1. **Scene Setup**: Camera, renderer, and lighting configuration
2. **Cube Generation**: Procedural 5×5 grid creation
3. **Physics Engine**: Custom gravity simulation with collision detection
4. **Animation System**: Smooth transitions with easing functions
5. **Event Handlers**: Mouse and touch input support

### Physics Features
- Gravity force calculation based on distance
- Velocity damping for smooth deceleration
- Collision avoidance between cubes
- Minimum distance constraints
- Position prediction for collision detection

## Usage

### Running the Application
Simply open `cube-gravity-matrix.html` in a modern web browser:

```bash
# Open directly in browser
open cube-gravity-matrix.html

# Or use a local server
python -m http.server 8000
# Then navigate to: http://localhost:8000/cube-gravity-matrix.html
```

### Controls
1. **Select Gravity Core**: Click or tap any cube
2. **Apply Gravity**: Drag mouse/finger to rotate space
3. **Reset**: Release mouse/finger to trigger reset sequence
4. **Watch**: Observe the automatic flip and color transformation

### Browser Requirements
- Modern browser with WebGL support
- Recommended: Chrome, Firefox, Safari, Edge (latest versions)
- Mobile devices supported with touch controls

## Configuration

Key parameters can be adjusted in the `CONFIG` object (line 46):

```javascript
const CONFIG = {
    CUBE_SIZE: 28,           // Cube dimension in mm
    GRID_SIZE: 5,            // 5×5 grid
    SPACING: 42,             // Spacing between cubes
    GRAVITY_STRENGTH: 0.08,  // Force of attraction
    DAMPING: 0.92,           // Motion damping factor
    MIN_DISTANCE: 30,        // Minimum cube separation
    RESET_DURATION: 600,     // Reset animation time (ms)
    FLIP_DURATION: 1000,     // Flip animation time (ms)
    HAPTIC_DURATION: 150     // Haptic feedback time (ms)
};
```

## Performance

- Optimized rendering with hardware acceleration
- Shadow mapping for realistic lighting
- Efficient collision detection
- Smooth 60 FPS animation on modern hardware

## License

MIT License - Feel free to use and modify for your projects.

## Credits

Built with Three.js - https://threejs.org
