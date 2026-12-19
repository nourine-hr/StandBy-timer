# Focus StandBy Timer
 
**Live version:** https://nourine-hr.github.io/StandBy-timer/
 
A StandBy-style focus timer for your phone. Big digits on a black background, a ring or full-screen progress style, color themes, and a focus guard that restarts the timer if you keep leaving the page.
 
It is a single HTML file with no dependencies, so there is nothing to install or build.
 
## Features
 
- StandBy-style countdown with large, easy-to-read digits on black
- Two progress styles:
  - **Ring**: a circle around the digits that empties as time runs down
  - **Fill** (the default): a full-screen panel that starts black and fills with color as the timer runs, like the iPhone StandBy timer
- Six color themes in Settings: yellow, red, pink, purple, blue and green
- Presets for 5, 10, 15, 25, 45 and 60 minutes, plus a custom time in minutes and seconds (just type it in and tap Start)
- Start, pause, resume and reset
- **Focus mode** (optional, off by default): turn it on in Settings. If you leave the page while the timer runs, you get a warning showing how many exits you have left. After two free exits, the next one restarts the timer.
- Landscape layout. In portrait, the page asks you to turn your phone sideways
- Keeps the screen awake while the timer runs, on browsers that support the Screen Wake Lock API (iOS 16.4 and later)
- **Pomodoro mode** in Settings: choose work minutes, break minutes and the number of rounds. It switches between work and break on its own
- A loud alarm and a flashing display when time is up. It follows your phone's silent switch
- Remembers your style and color choice in the browser
- Can be added to the Home Screen
 
## Use it on your phone
 
1. Open the live link above in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Pick a style and a color, choose a duration, and tap **Start**.
 
### Optional: lock your phone to the timer
 
The focus guard counts how often you leave the page, but a web page cannot stop you from leaving. To lock the phone to the timer, use iOS Guided Access:
 
1. Go to Settings, Accessibility, then Guided Access, and turn it on.
2. Open the timer and start it.
3. Triple-click the side button and tap **Start**.
 
You will need your passcode to leave.
 
## Limitations
 
- The warning appears when you come back to the page, not while you are away. A web page cannot show anything once you have left it.
- Locking the screen counts as leaving the page.
- The timer keeps accurate time while the page is in the background, but the end-of-timer beep may not play until you reopen it.
- The screen has to stay on while the timer runs, so it uses some battery.
- Vibration is not supported in iOS Safari.
- Screen wake lock depends on browser support. If your screen still dims, increase Auto-Lock in your phone settings.
 
## Customize
 
Everything lives in `index.html`:
 
- **Presets**: edit the list of minutes in the `[5,10,15,25,45,60]` array.
- **Free exits**: change `MAXLEAVES` (default `2`).
- **Colors**: edit the `COLORS` object, where each entry holds the accent, dim, panel and button colors.
 