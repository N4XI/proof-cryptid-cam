# NYX — Proof: Cryptid Cam

Protected loader for the NYX script **Proof: Cryptid Cam** (Roblox, Lynx executor).

## Launch

In the Lynx executor console:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/N4XI/proof-cryptid-cam/main/loader.lua"))()
```

The loader downloads the encrypted bundle, decrypts it in memory and starts the cheat: NYX brand splash, ESP for cryptids, auto-scan / auto-photo, teleport, catalog tracker and the menu (`Insert` / `RightShift`).

## How it works

- `loader.lua` — tiny loader: fetches `payload.dat`, decodes it and runs the bundle in memory.
- `payload.dat` — the script bundle encrypted with a 64-byte rolling XOR key (base64-wrapped). The raw Luau source is not published here; the key is only assembled at runtime inside the loader. Do not edit or re-host these files — players' loaders point at `raw.githubusercontent.com/N4XI/proof-cryptid-cam/main/payload.dat`.
- New builds are produced by `tools/pack.py` from the private working copy and force-pushed here.

## NYX community

- Discord: https://discord.gg/ceJk9Ge6uT
- Bot posts: `#games` (supported games, banner) and `#script` (latest bundle).
