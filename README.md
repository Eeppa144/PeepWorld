markdown
# 🛠️ PeepWorld - Source Code & Build Pipeline

Welcome to the **Build** branch! This branch contains the raw source code, assets, and the Python build pipeline used to create PeepWorld.

## 📁 Repository Structure

*   `/js` - The 23 pure JavaScript modules handling the engine, AI, rendering, and UI.
*   `/data` - JSON files for spritesheets, events, and building configurations.
*   `/assets` - Original 2D PNGs and audio files.
*   `build_html.py` - The magic script that compresses everything into a single file.
*   `template.html` - The base HTML file used for compilation.

## ⚙️ The Build Pipeline

PeepWorld is built entirely with vanilla HTML/CSS/JS and compressed into a single, offline-capable file. 

To build the game yourself:
1. Ensure you have **Python 3** installed.
2. Open your terminal in the root of this branch.
3. Run the build script:
   ```bash
   python build_html.py
The script will read all assets, Base64-encode the images and audio, inline the JS modules, and output a fully playable PeepWorld_Compiled.html file in the root directory.

(The script is designed to handle large asset payloads efficiently without causing RAM spikes, a technique refined from previous single-file HTML projects.)

🧠 Architecture Notes
Engine: Custom 2D Canvas renderer with Y-sorting to handle 500+ autonomous entities at 60fps.

State Management: The game uses a robust state machine to switch between Main Menu, Game Mode Selector, Classic Mode, From Scratch Mode, and Mayor Mode.

AI: Peeps use a utility-based AI system to determine their actions (wander, chat, buy hats, commit crimes, flee).

🚀 Looking for the compiled game?
If you just want to play the game, head over to the game branch to download the ready-to-play HTML files.

📜 Credits
Game Design & Direction: Eeppa

AI Coding Assistance: Z.ai GLM 5.3, ChatGPT 6 Luna

Original Inspiration: Nicky Case's "We Become What We Behold" (CC0)
