# 🏙️ PeepWorld

> **An autonomous society simulator inspired by We Become What We Behold. Manage viruses, protests, and a town full of peeps—or play as the Mayor.**

**PeepWorld** is a pure HTML/CSS/JavaScript sandbox game where you oversee a tiny, chaotic town. Watch citizens buy hats, form friend groups, start protests, and catch a deadly virus. Implement quarantines, fund vaccines, and use police patrols to keep the peace. But be careful—if the town falls into anarchy, you might have to make the ultimate choice: **Purge**.

**Now featuring Mayor Mode:** Step out of the UI and directly into the town. Walk the streets, take photographs... and yes, draw a gun.

---

## 🎮 Play the Game

*   **Latest Version:** [Play PeepWorld v3 (Single HTML File)](./game/PeepWorld_V3.html) *(Right-click -> Save As -> double-click to play! No server required.)*
*   **Want to see where it started?** [Play v1](./game/PeepWorld_V1.html)

*(If you host this on GitHub Pages, link it here instead!)*

---

## ✨ Features

*   **Autonomous Citizens:** 500+ peeps with their own moods, economies, friend circles, and daily routines. They buy hats, chat, and wander the town square.
*   **Pandemic Management:** Balance the spread of a mutating virus against public trust. Lockdowns, quarantines, and vaccinations save lives but cost money and cause unrest.
*   **The Political Spiral:** Protests erupt. Love-shirt activists fight for infected rights. Criminals exploit the chaos. The event log tells the story of a society collapsing in real-time.
*   **Mayor Mode:** Take direct control. Use WASD to move, take photos to sway public opinion, or draw a weapon to enforce your rule. (Trust us, the town reacts).
*   **The Purge:** When all else fails, a desperate emergency cull. It will save the town, but it will destroy your legacy.

---

## 🛠️ Technical Flex (The "Pure JS" Approach)

PeepWorld is built without heavy game engines like Unity, Godot, or even React. It is a raw, high-performance web sandbox:

*   **Vanilla Canvas / DOM:** All rendering is handled via HTML5 Canvas and standard CSS overlays.
*   **The Build Pipeline (`build_html.py`):** The entire game—23 JavaScript modules, 64 sprite images, 16 sound files, and 29 JSON data files—is compressed and inlined into **one single standalone HTML file** (~2.2MB). 
*   **Performance:** Sustains 60 FPS with over 500 autonomous entities, chatting logic, and particle effects.

### 📂 Repository Structure
*   `/build` - Contains the Python build script and all raw source code/assets.
*   `/game` - Contains the compiled, playable single-file HTML versions of the game.
*   `LICENSE` - MIT License and third-party credits.

---

## 📸 Screenshots

*<img width="731" height="531" alt="image" src="https://github.com/user-attachments/assets/3c7a01eb-d707-44a9-b394-7f8db0084ae8" />
*
*"The Mayor firing into the air while the town square protests."*

*<img width="736" height="426" alt="image" src="https://github.com/user-attachments/assets/1c6dd303-3a11-49de-a0b6-684f73e8a262" />
*
*"Managing an outbreak. Note the red, transparent infected peeps inside the quarantine zone."*

---

## 📜 Credits & License

*   **Created by:** Eeppa
*   **Game Design:** Eeppa, assisted by ChatGPT 6 Luna.
*   **Code Implementation:** Assisted by Z.ai GLM 5.3.
*   **Inspiration & Art:** This project utilizes art and code inspired by **"We Become What We Behold"** created by **Nicky Case**, which is released under the **CC0 1.0 Universal (Public Domain Dedication)** license. [Original Repo](https://github.com/ncase/wbwwb).
*   **Audio:** Sound effects are licensed under CC0 and CC BY. Full attributions are listed in the `LICENSE` file.

This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

---

## 🤝 Contributing
Pull requests are welcome! Whether it's adding new hats for the peeps, optimizing the canvas rendering, or introducing new ways for the town to fall into anarchy, feel free to fork the repo and submit a PR. 

If you spot a bug (e.g., the Mayor rendering behind the crowd), please open an issue!
