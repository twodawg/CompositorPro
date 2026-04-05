Chroma Compositor Pro 🎨


A high-performance, browser-based image compositing engine designed for advanced Chroma Key (green screen) workflows. This tool allows users to stack multiple images, manipulate transparency using RGB-specific color keys, and export high-resolution compositions—all within a single, portable HTML file.

✨ Features
Layered Compositing Engine: Add an unlimited number of layers with independent properties.
Advanced Chroma Keying:
Individual control over Red, Green, and Blue key values.
Adjustable Threshold (Tolerance) to fine-tune edge transparency.
Resolution Locking: The composition resolution is automatically locked to the dimensions of the first image imported, ensuring pixel-perfect output.
Professional Dark Mode UI: A high-contrast, "Zinc" inspired interface designed for long editing sessions.
Dynamic Viewport: The workspace scales to fit your browser window while maintaining the integrity of the fixed-resolution canvas.
Full Spatial Control: Supports both positive and negative X/Y translations, allowing you to move layers entirely off-canvas for complex framing.
Zero Installation: No build steps, no npm install, and no server required. Works directly from your local file system.
High-Res Export: One-click "Save Composition" feature to export your work as a lossless PNG.
🚀 Quick Start
Download the index.html file from this repository.
Open the file in any modern web browser (Chrome, Firefox, Edge, or Safari).
Import your Background: Click "＋ Import Layer" and select your base image. This sets the project resolution.
Add Overlays: Import subsequent images (e.g., green-screen assets).
Compose: Use the sidebar controls to adjust position, scale, and Chroma Key settings.
Export: Click "💾 Save Composition" to download your finished masterpiece.
🛠 Technical Overview
The application leverages a sophisticated Offscreen Canvas Rendering Pipeline:

Layer Isolation: Each layer is rendered onto an independent OffscreenCanvas buffer.
Pixel-Level Manipulation: The Chroma Key algorithm performs per-pixel math on the buffer, calculating Euclidean distance between the pixel color and the target RGB key within the defined threshold.
Alpha Compositing: Once transparency is calculated, the processed buffers are stamped onto the primary mainCanvas using global alpha compositing, ensuring that layers correctly interact with those beneath them.
📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

Built with ❤️ and Gemma4 26b
