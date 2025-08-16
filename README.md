
# ModernHouse (Paper/Spigot Plugin)

A very simple `/modernhouse` command that builds a small modern-style house (quartz + glass).

## Build on GitHub (easiest)
1. Upload this project to a new GitHub repo.
2. Go to **Actions** tab → run **Build Plugin**.
3. When finished, download artifact **ModernHouse-jar**.
4. Inside you’ll find `ModernHouse-1.0.0.jar`.

## Build locally
1. Install **Java 17**.
2. Run:
   ```bash
   ./gradlew build -x test
   ```
3. The jar will be in `build/libs/ModernHouse-1.0.0.jar`.

## Install
- Upload jar to `/plugins` on your Minecraft Paper/Spigot server (1.20+).
- Restart server.
- Run `/modernhouse` to spawn a house.
