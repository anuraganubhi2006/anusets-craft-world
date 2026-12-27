# ANUSETS CRAFT WORLD (stage 1)

## Run
Needs Node 18+.
    npm install
    npm run dev        # open the Network address on your phone
## Production build
    npm run build      # output in dist/
## Android APK (needs Android Studio)
    npm i @capacitor/core @capacitor/android
    npm i -D @capacitor/cli
    npx cap init "ANUSETS CRAFT WORLD" com.anusets.craftworld --web-dir dist
    npm run build
    npx cap add android
    npx cap sync
    npx cap open android   # Build > Build APK(s)
Use the Node version your Capacitor release requires.

## Keyboard
WASD move, Space jump, C crouch, Shift run, E break, Q place, F fly, V camera, 1-9 slot.

## Done
Chunked seeded terrain, caves, ores, trees, rivers, instanced rendering, movement, two camera views, break/place, hotbar, IndexedDB saves, touch controls, simple day/night.

## Not yet built
Health, hunger, mobs, crafting, furnace, tools, armor, full inventory, drag and drop, dropped items, flowers, structures, difficulty, settings, About, animated menu, shadows, water animation, clouds, stars, weather, sound.
