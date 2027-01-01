# Troubleshooting & FAQ

---

## Installation & First-Run Security Prompts

### Windows shows "Windows protected your PC" (SmartScreen)
MiniCut is currently distributed as an independent free release without a paid Windows code-signing certificate.
- Click **More info** (*Thông tin khác*) → **Run anyway** (*Vẫn chạy*).
- You can always verify the integrity of your download against `SHA256SUMS.txt` on the [Releases page](https://github.com/vantu03/minicut/releases).

### macOS says "MiniCut cannot be opened" or "App is damaged / unverified developer"
macOS Gatekeeper flags apps that are not signed with a paid Apple Developer ID certificate.
1. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
2. Or remove the macOS download quarantine flag in Terminal:
   ```sh
   xattr -cr /Applications/MiniCut.app
   ```

### Double-clicking `.deb` on Ubuntu 24.04+ opens Archive Manager
On Ubuntu 24.04+, GNOME Files opens local `.deb` files in Archive Manager by default. Install cleanly from Terminal:
```sh
sudo apt install ./MiniCut-1.2.16-linux-x64.deb
```
Or use the universal per-user `MiniCut-1.2.16-linux-x64-setup` installer (no `sudo` required).

---

## Updates & User Data Safety

### Will updating delete my projects or imported media?
**No.** Updating only replaces the application binaries. Your projects, media library, downloaded assets, and settings are stored separately in your user data directory and are preserved across updates and reinstalls.

### How do in-app updates work?
MiniCut checks for updates in **Settings → Updates** (supporting both **Stable** and **Beta** channels). When updating from the previous release, MiniCut automatically downloads a small signed incremental patch (`~5 MB`) instead of the full `~54 MB` package, verifies its signature and SHA-256 checksum, and rolls back automatically if the new version fails to start.

If you run a portable copy from a read-only folder or cannot apply an update in-app, click **Download installer** in the update prompt to download the latest installer directly.

---

## Playback & Export Tips

### Export or preview feels slower than expected
- Ensure your graphics drivers are up to date so hardware-accelerated preview and encoding are available.
- In the **Export** dialog, keep **Hardware acceleration** enabled and try the **Balanced** or **Speed** preset for faster renders.
- For very high-resolution (4K) multi-track timelines on laptops without dedicated GPUs, keep unused background apps closed to free memory.

### Green-screen (Chroma Key) leaves a slight halo around hair or edges
- Re-pick the background color closer to the subject's edge (not the brightest corner of the screen).
- Increase **Clean up edge** to suppress green/blue color spill, and add a small amount of **Feather edge** (`10–25%`) for natural blending.

---

## MCP AI Connection Issues

### My AI assistant cannot connect to MiniCut
1. Verify **Settings → MCP** is turned **ON** (it is disabled by default) and MiniCut Desktop is currently running.
2. Confirm the port in your AI client config matches the port shown in **Settings → MCP**.
3. If you clicked **Rotate token**, click **Copy MCP config** again and update the `Authorization: Bearer ...` header in your client config.
4. On the same computer, connect to `http://127.0.0.1:<port>/mcp`. For another device on a trusted local network, enable LAN access and copy the LAN configuration from **Settings → MCP**.

---

## Need More Help?

Open an issue with your OS version, MiniCut version, and steps to reproduce:
https://github.com/vantu03/minicut/issues
