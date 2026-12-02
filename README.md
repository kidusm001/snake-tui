# Snake TUI in Bend

A classic Snake game built for the terminal using [Bend](https://github.com/HigherOrderCO/Bend), featuring parallel rendering, formal invariant verification, and interactive TUI gameplay.

[![asciicast](https://asciinema.org/a/FMrRv0isbMIdNhsU.svg)](https://asciinema.org/a/FMrRv0isbMIdNhsU)

---

## Quick Start: Install to PATH & Auto-Update (Linux)

You do **not** need Bend or any compiler installed on your PC! Install `snake-tui` globally into your `PATH` with one command:

```bash
curl -fsSL https://raw.githubusercontent.com/kidusm001/snake-tui/main/install.sh | sh
```

Then run `snake-tui` from anywhere in your terminal:

```bash
snake-tui
```

- **Built-in Pre-Play Updater**: On launch, `snake-tui` checks GitHub Releases against its own SHA-256 hash. If a newer build is available, press `[U]` to download, verify, replace, and relaunch automatically before playing (or press `Enter` / `[S]` to skip, and if offline it launches immediately).
- **Persistent High Scores**: Saved to `~/.local/share/snake-tui/highscore.bin` so records follow you regardless of which folder you run `snake-tui` from.

Alternatively, download the standalone binary manually from [GitHub Releases](https://github.com/kidusm001/snake-tui/releases):

```bash
curl -LO https://github.com/kidusm001/snake-tui/releases/latest/download/snake-tui
chmod +x snake-tui
./snake-tui
```

---

## Zero-Config LAN Multiplayer (Room Auto-Discovery)

Playing with friends on your local Wi-Fi or LAN is completely automated:
1. **Host PC**: Run `snake-tui`, pick your speed with `[D]`, and select:
   - `[2] Host LAN Co-op` or `[3] Host LAN Versus`.
   - The game opens a named room (using your hostname or `SNAKE_ROOM_NAME`) and broadcasts a live beacon on the local network.
2. **Joining PC**: Run `snake-tui` and select:
   - `[4] Join LAN Room`.
   - You'll see a live **LAN Room Browser** listing every active room (`Mode`, `Room / Host IP`, and `Speed`).
   - Pick any room with `[1-9]` or `↑/↓ + Enter` to connect immediately (or press `[M]` for manual IP entry over Tailscale/VPN).
   - **Versus Win Tracking & Mutual Restart**: Versus matches count total round wins (`W:1`, `W:2`) across rounds, and pressing `[R]` in 2-player modes requires confirmation from **both** players before restarting!

---

## Playing with VPNs & Over the Internet (Tailscale)

### 1. Consumer VPNs on Local Wi-Fi (NordVPN, Mullvad, Proton, ExpressVPN)
By default, commercial VPNs enable **LAN isolation / kill switch** (blocking traffic to private subnets like `192.168.x.x` to prevent leaks). To play on local Wi-Fi while keeping your VPN connected, enable local network sharing:
- **NordVPN**: Run `nordvpn set lan-discovery enable` (or toggle "LAN Discovery" in settings).
- **Mullvad**: Run `mullvad lan set allow` (or Settings ➔ VPN settings ➔ Local network sharing ON).
- **ProtonVPN**: Settings ➔ Advanced ➔ Enable "Allow LAN connections".
- **ExpressVPN**: Options ➔ General ➔ Check "Allow access to devices on local network".
- **Surfshark**: Settings ➔ VPN Settings ➔ Toggle "Invisible on LAN" OFF.
- **Private Internet Access (PIA)**: Settings ➔ Network ➔ Check "Allow LAN Traffic".
- **WireGuard**: In your `.conf`, make sure `AllowedIPs` does not capture your physical subnet.

### 2. Playing from Anywhere in the World (Tailscale / ZeroTier)
You don't need port forwarding, router configuration, or even to be on the same Wi-Fi! You can play across different cities or networks using [Tailscale](https://tailscale.com):
1. Both players install Tailscale.
2. The host runs `./snake-tui` and selects Host (the room screen will automatically detect and show your **Tailscale IP**, e.g. `100.x.y.z`).
3. The joining player selects Join, and enters the host's Tailscale IP at the prompt.
4. Enjoy encrypted, low-latency multiplayer from anywhere in the world!

---

## Features

- **Pure Functional Logic**: The core game mechanics in [`snake.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/snake.bend) are 100% pure, deterministic, and formally verified.
- **4 Difficulty Levels (`[D]` / `←/→`)**:
  - `🐢 Easy` (165ms steady pace)
  - `🐍 Normal` (120ms, progressively speeds up to 75ms)
  - `🔥 Hard` (85ms, accelerates to 55ms)
  - `⚡ Turbo` (60ms, extreme acceleration to 40ms)
  - Separate per-difficulty binary high scores + automatic difficulty sync for LAN Host & Join!
- **Multiple Game Modes**:
  - **Solo Classic**: Traditional 1-player high score chase with persistent binary records.
  - **Co-op Mode (2 Players, 1 Snake)**: Two players steer the same snake cooperatively! Playable over LAN or on the same keyboard.
  - **Versus Mode (2 Snakes Duel)**: Green Snake (P1) vs Purple Snake (P2) battling for apples in the same arena. Crashing into the opponent or walls results in death! Playable over LAN or on the same keyboard.
- **LAN Multiplayer Networking**: Built-in peer-to-peer TCP networking with automatic local IP discovery, zero-desync deterministic lockstep input exchange, and manual host IP prompts.
- **Parallel Grid Rendering**: Utilizes Bend's parallel call primitives (`a b = f(...) g(...)`) in [`snake.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/snake.bend) to render quadrants and rows in parallel across CPU/GPU cores.
- **Formal Verification (Laws & Proofs)**:
  - [`LAWS.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/LAWS.bend): Mathematical definitions of game invariants (direction reversal prevention, movement coordinates, out-of-bounds safety, growth mechanics, safe food generation, co-op turn steering, versus collision resolution).
  - [`PROOF.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/PROOF.bend): Formal proofs checked by Bend's theorem prover (`bend PROOF.bend` passes with `ALL PROOFS CHECK`).
- **Persistent High Score Tracking**: Real-time high score updates during gameplay, saved automatically to disk (`highscore.bin`), preserved across sessions, and highlighted with celebratory game-over banners (`🎉 NEW HIGH SCORE! 🏆`).
- **Textured Scale Snake Graphics**: Reptile-scale shaded body (`▓▓` / `▒▒`), bright solid lime & magenta heads (`██`), red apple (`🍎`), crash indicator (`✖✖`), and neon blue double-line arcade cabinet (`╔═══╗`, `║   ║`, `╚═══╝`).
- **Low-Latency TUI**: Raw mode terminal driver with ANSI colors, non-blocking keyboard polling, and arrow key escape sequence parsing.

---

## Game Modes & Controls

### Main Menu
Select your mode at launch:
- `[1]` Solo Classic
- `[2]` Host LAN Co-op
- `[3]` Host LAN Versus
- `[4]` Join LAN Room (Interactive Room Browser)
- `[5]` Local Co-op (1 Keyboard)
- `[6]` Local Versus (1 Keyboard)
- `[D]` / `←/→`: Cycle Difficulty (`Easy`, `Normal`, `Hard`, `Turbo`)
- `[Q]` Quit

### In-Game Controls
- **Solo & LAN Play**: Use `W/A/S/D` or Arrow Keys `↑/←/↓/→` (each player controls their own screen).
- **Local 2-Player (Same Keyboard)**:
  - **Player 1**: `W` (Up), `A` (Left), `S` (Down), `D` (Right), `R` (Vote Restart)
  - **Player 2**: `↑` (Up), `←` (Left), `↓` (Down), `→` (Right) or `I/J/K/L`, `O` / `Enter` (Confirm Restart)
- **LAN Multiplayer Restart**: Both players must press `R` on their own PC before a round resets (Versus keeps total round wins across restarts).
- **Global**:
  - `R`: Restart / Vote Restart
  - `M`: Return to Main Menu
  - `Q` / `Esc`: Quit / Cancel

---

## How to Run

### 1. Run directly with Bend
```bash
bend main.bend
```

### 2. Compile to a high-performance native binary
```bash
bend main.bend -o snake-tui
./snake-tui
```

---

## Verifying Proofs

To run the formal theorem verification:
```bash
bend PROOF.bend
```
Output:
```
ALL PROOFS CHECK
Use --verdict for mathematical validity.
```

---

## Project Structure

- [`snake.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/snake.bend): Pure Snake state transitions, collision detection, food generation, and parallel rendering.
- [`LAWS.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/LAWS.bend): Formal laws defining game invariants.
- [`PROOF.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/PROOF.bend): Proof implementations verifying all rules in `LAWS.bend`.
- [`terminal.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/terminal.bend): Effect declarations for raw terminal manipulation.
- [`terminal.c`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/terminal.c): C effect implementation for native builds.
- [`terminal.js`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/terminal.js): JS effect implementation for direct `bend` execution.
- [`main.bend`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/main.bend): Interactive TUI event loop and entrypoint.
- [`AGENTS.md`](file:///home/Kidus.Mesfin/workspace/github.com/kidusm001/snake-tui/AGENTS.md): Development instructions for Bend agents.
