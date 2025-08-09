NumBlast - Match-3 Puzzle Game in Assembly 💥

NumBlast is an addictive match-3 puzzle game built entirely in x86 Assembly language! Swap numbered tiles, create explosive combinations, and strategically clear the board across challenging levels. With colorful visuals, bomb mechanics, and intelligent blockers, this game demonstrates advanced low-level programming techniques in a fun package.

🔥 Key Features
Three Unique Levels with increasing difficulty

Bomb Mechanics - Create special bombs that clear all matching numbers

Strategic Blockers - Overcome immovable obstacles in advanced levels

Dynamic Crushing System - Automatic cascading tile replacement

Scoring System - Earn points for combos and special moves

Mouse-Controlled Interface - Smooth tile selection and swapping

Player Profiles - Save your name and track progress

Visually Appealing UI - Color-coded tiles with smooth animations

🎮 How to Play
Swap adjacent tiles to create rows/columns of 3+ matching numbers

Create bombs by matching 4+ tiles - these clear all matching numbers

Overcome blockers (X tiles) in Level 3 using special combinations

Complete each level before running out of moves

Earn maximum points by creating large combos and chain reactions

🚀 Game Mechanics
Level	Board Layout	Special Features
1	Standard 10x10 grid	Basic matching
2	Restricted zones	Strategic positioning
3	Random blockers	Bomb prioritization
⚙️ Installation & Running
Install DOSBox

Install MASM/TASM assembler

Clone repository:

bash
git clone https://github.com/yourusername/number-crush.git
Assemble and run:

bash
tasm /zi GAME.ASM
tlink /v GAME.OBJ
GAME.EXE
📸 Screenshots
Level 1
https://level1.png
Standard gameplay with number matching

Level 2
https://level2.png
Restricted zones requiring strategic moves

Level 3
https://level3.png
Blockers (X) and bomb (B) mechanics

🛠 Technical Highlights
Optimized Assembly Code with efficient memory management

Procedural Generation using custom LCG algorithm:

asm
generateRandomNum proc
    mov AX, primeOne  
    mov BX, 1
    mul BX
    add AX, primeTwo 
    mov BH, randRange
    div BH
    mov randNum, AH
    inc randNum
Real-time Mouse Handling with interrupt 33h

Advanced Grid Algorithms for crushing and tile replacement

Multi-digit Score Display using stack manipulation

🌟 Future Enhancements
Add sound effects and background music

Implement time-based challenges

Create level editor mode

Add online highscore leaderboard

Port to modern platforms using WASM

👏 Credits
Developed as a final project for CSC 322 - Computer Architecture
Department of Computer Science, University of Peshawar

Developers:
Absar Khalid


⭐ Star this repo if you love assembly programming and retro-style games!
💡 Contributions welcome - open issues for suggestions or optimization ideas
