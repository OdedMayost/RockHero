# Rock Hero

A Guitar-Hero-style rhythm game for two players over a LAN, written in **Python** with **pygame**, on top of a **custom UDP protocol** and a multithreaded game server. Arrows fall down four lanes in time with a song; hit the matching key when an arrow reaches the bottom. Miss an arrow and you lose a heart. The last player with hearts wins.

11th-grade Computer Science (Cyber) project · Herzog High School, Kfar Saba · 2020–2021

![Gameplay](docs/rockhero-gameplay.gif)

## Features

- **Accounts:** sign up and log in. The server stores passwords as SHA-256 hashes.
- **Online mode:** the server pairs two waiting players, picks one song for both, and generates the arrow sequence itself so both players get exactly the same arrows. Each player also sees the opponent's hits.
- **Offline mode:** a single-player practice game with a score counter.
- **Rules:** 3 hearts per player. A missed arrow costs a full heart; pressing a key with no arrow there costs half a heart.

## Architecture

```mermaid
sequenceDiagram
    participant A as Player A (ClientGame.py)
    participant S as Server (ServerGame.py, UDP 50000)
    participant B as Player B (ClientGame.py)
    A->>S: SGNIN~user~password
    S-->>A: LOGIN~1
    A->>S: ONGAM (wait for an opponent)
    B->>S: ONGAM
    S-->>A: START + GSONG~n
    S-->>B: START + GSONG~n
    loop every 600 ms
        S-->>A: ARROW~lane
        S-->>B: ARROW~lane
    end
    A->>S: PRESS~1
    S-->>B: ENKEY~1 (show the opponent's hit)
    B->>S: MISSA~0 (out of hearts)
    S-->>B: ENDED~0
    S-->>A: ENDED~1 (A wins)
```

- **Server:** one UDP socket. The main loop receives every datagram and stores it in a per-client message slot; a worker thread per client address handles that client's messages. Shared dictionaries (clients, matched pairs, game state) are protected with `threading.Lock`.
- **Client:** pygame screens for login, sign-up, game choice, instructions and the game itself, plus a background thread that listens to the server during an online game.

| Message | Direction | Meaning |
|---|---|---|
| `SGNUP` / `SGNIN` | client → server | Sign up / log in (`~`-separated fields) |
| `REGIS` / `LOGIN` | server → client | Result: `1` = success, `0` = failure |
| `ONGAM` / `OFGAM` | client → server | Start an online / offline game |
| `START` / `BEGIN` | server → client | The online / offline game starts |
| `GSONG` | server → both | Index of the song to play |
| `ARROW` | server → both | The next arrow's lane (0–3) |
| `PRESS` → `ENKEY` | client → server → opponent | A key hit, relayed to the opponent's screen |
| `MISSA` / `EMISS` | client → server → opponent | A missed arrow |
| `QUITE` / `ENDED` | both ways | A player left / the game ended (`1` = you won) |

## Run it

The project was built and tested on **Windows** (it uses Windows-style paths).

1. Install Python 3 and pygame: `pip install -r requirements.txt`
2. Add music: put a few `.mp3` files in `Music/`. The original songs are not included because they are copyrighted. Both players should use the same files.
3. Start the server: `python ServerGame.py`
4. In `Constants.py`, set `SRV_IP` to the server computer's IP address.
5. On each player's computer, from the project folder: `python ClientGame.py`

The offline mode also needs the server, because players log in first.

## Repository contents

| File | Role |
|---|---|
| `ServerGame.py` | UDP game server: accounts, matchmaking, song and arrow generation, game results |
| `ClientGame.py` | Entry point: login, sign-up, menus and instructions |
| `OnlineGame.py` / `OfflineGame.py` | The two game modes |
| `Arrow.py`, `Life.py`, `Score.py` | Game objects (pygame sprites) |
| `Constants.py` | Window size, colors, server IP and port |
| `Images/`, `Fonts/` | Game art and fonts |
