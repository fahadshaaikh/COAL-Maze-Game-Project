# Maze Game in x86 Assembly

A console maze game written in 32-bit x86 assembly (MASM) with the Irvine32 library, for the COAL lab (EL-2003) at FAST-NUCES Karachi.

Muhammad Fahad Shaikh, 23K-0579, Section J.

## What it does

- Title screen with ASCII-art banners.
- Main menu: play a random maze, pick Maze 1 or Maze 2, or exit.
- Move the yellow **B** with the arrow keys to reach the **T**. Walls (`#`) block movement.
- A move counter shows how many moves you have made.
- An animated "YOU WIN" banner with your move count, then back to the menu.

## Requirements

- Windows
- Visual Studio 2022 with the **Desktop development with C++** workload (it includes MASM)
- The Irvine32 library installed in `C:\Irvine`

## Build and run

1. Open `MazeGame.sln` in Visual Studio 2022.
2. Check that the toolbar shows **Debug** and **x86**.
3. Press **Ctrl+F5**.

Maximise the console window, because the game is laid out for a screen 120 columns wide.

## Controls

| Key | Action |
|---|---|
| 1, 2, 3 then Enter | Choose a menu option |
| Arrow keys | Move |
| ESC | Quit the program |
| Any key | Continue from the title or win screen |

## Files

| File | Contents |
|---|---|
| `main.asm` | Full source code |
| `MazeGame.sln`, `MazeGame.vcxproj` | Visual Studio project |
| `docs/COAL_Proposal_MazeGame.docx` | Project proposal |
| `docs/COAL_FinalReport_J_MazeGame.docx` | Final report |
| `docs/COAL_Video_Script_MazeGame.docx` | Video demonstration script |
