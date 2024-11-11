# Diablo Web Wiki

## About the Project

**Diablo Web** is a web-based port of the original Diablo game, allowing you to enjoy the classic experience right in your browser using modern technologies like Vite and TypeScript.

This project was initially based on [DiabloWeb](https://github.com/d07RiV/diabloweb) by d07RiV. After fixing compatibility issues with Node 22 and updating the packages, the project was rewritten using Vite and TypeScript.

The project also relies on the work of the [devilution](https://github.com/diasurgical/devilution) team, thanks to whom Diablo 1 became accessible in web browsers through WebAssembly.

## Getting Started

### Requirements

- **Node.js** version 22 or higher
- **npm** installed on your machine

### Installation

1. Clone the repository:

    ```bash
    git clone https://github.com/JohnImril/diablo_web.git
    ```

2. Navigate to the project directory:

    ```bash
    cd diablo_web
    ```

3. Install dependencies:

    ```bash
    npm install
    ```

### Running the Project

1. Start the development server:

    ```bash
    npm run dev
    ```

2. Open `http://localhost:5173/diablo_web/` in your browser.

### Building for Production

To build the project for production, run:

```bash
npm run build
```

The build artifacts will be located in the `dist/` directory.

## Multiplayer

The project supports multiplayer via WebRTC. However, due to the nature of WebRTC and limitations from some network providers, you may need to use a **VPN** for stable multiplayer gameplay.

### Setting Up Multiplayer with VPN

- **VPN Connection**: Ensure that all players are connected to the same VPN service. This will provide a stable P2P connection between players.
- **Choosing a VPN Service**: It is recommended to use reliable VPN services that support high-speed connections with minimal latency.
- **Setup**: After connecting to the VPN, launch the game and create or join a multiplayer session as usual.

## Troubleshooting

If you encounter issues:

- **Compatibility**: Make sure you are using Node.js version 22 or higher.
- **Dependencies**: Ensure all dependencies are correctly installed via `npm install`.
- **Game Files**: Verify that `spawn.mpq` are located in the `public` folder.
- **Multiplayer**: If you experience connection problems, try using a VPN.

## Contributing

Contributions are welcome! If you find a bug or have suggestions for improvement, please open an issue or submit a pull request.

## Acknowledgements

Special thanks to [d07RiV](https://github.com/d07RiV) for the original DiabloWeb project, which served as the foundation for this work. Also, thanks to the [devilution](https://github.com/diasurgical/devilution) team for their incredible work, making Diablo 1 accessible on modern platforms.