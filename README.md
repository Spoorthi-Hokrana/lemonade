# 🍋 Lemonade - A 2D Pixel Art Adventure

A charming 2D top-down pixel art game developed with the LÖVE2D framework. Explore tile-based maps with a character-controlled sprite, featuring smooth animations, collision detection, and dynamic camera following.

## 🎮 Gameplay

- **Explore** beautifully crafted pixel art environments
- **Control** your character with smooth, responsive movements
- **Discover** secrets and hidden areas in tile-based maps
- **Experience** dynamic camera that follows your every move

## 🚀 Quick Start

### Prerequisites
- [LÖVE2D](https://love2d.org/) version 11.4 or later

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Spoorthi-Hokrana/lemonade.git
   cd lemonade
   ```

2. Run the game:
   ```bash
   love .
   # Or on some systems:
   love .
   ```

### Controls
- **Arrow Keys** or **WASD**: Move character
- **Space**: Interact/Action
- **Escape**: Pause/Menu

## 🛠️ Features

- **Smooth Animation System** powered by anim8 library
- **Physics & Collision Detection** using Windfield physics
- **Dynamic Camera** that smoothly follows the player
- **Tile-Based Map System** for easy level design
- **Pixel-Perfect Art Style** with nearest-neighbor filtering

## 📁 Project Structure

```
lemonade/
├── main.lua          # Main game entry point
├── README.md         # This file
├── libraries/        # Third-party libraries (windfield, anim8, camera)
├── maps/            # Tile maps and level data
├── sprites/         # Character and object spritesheets
└── sounds/          # Audio assets
```

## 🧩 Dependencies

This project uses:
- [Windfield](https://github.com/a327ex/windfield) - Physics and collision detection
- [anim8](https://github.com/kikito/anim8) - Sprite animation library
- [camera](https://github.com/a327ex/camera) - Camera management

All dependencies are included in the `libraries/` directory.

## 🎨 Development

### Running in Development Mode
```bash
love . --console  # Opens debug console
```

### Creating New Maps
1. Add tile images to `maps/tiles/`
2. Create map data files in `maps/`
3. Update the map loading logic in `main.lua`

### Adding New Sprites
1. Add sprite sheets to `sprites/`
2. Update animation definitions in `main.lua`
3. Adjust collision shapes if needed

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Commit your changes** (`git commit -m 'Add amazing feature'`)
4. **Push to the branch** (`git push origin feature/amazing-feature`)
5. **Open a Pull Request**

### Development Guidelines
- Follow Lua coding conventions
- Test changes with multiple map sizes
- Ensure animations remain smooth at 60 FPS
- Update documentation when adding new features

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- **LÖVE2D Community** for the amazing framework
- **Windfield, anim8, camera library authors**
- **Pixel artists** who inspire the art style

## 📊 Performance Tips

- Keep sprite sheets power-of-two sized
- Batch draw calls when possible
- Use object pooling for frequent spawn/despawn
- Limit particle effects on low-end devices

---

**Happy gaming!** 🎮 If you enjoy Lemonade, consider starring the repository or contributing to its development.