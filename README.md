# Tonight Only

English | [日本語](README.ja.md)

Design a theater marquee sign in your browser. Light it up full screen on a phone or computer, or send it to someone as a link.

**[Open Tonight Only](https://hugesesame.github.io/tonight-only/)**

![The editor with the Movie Palace frame](screenshots/editor.png)

## Features

- **Ten frames:** Movie Palace, Art Deco, Streamline, Drive-In, Art House, Airport, Ballpark, Jazz Club, Pub, and Carnival. Your theater name is set into each one in a matching typeface.
- **Three reader boards:** Changeable letters, Black Felt, and LED Dot. Up to six lines, each in the standard color or red.
- **Six light patterns:** Off, Steady, Chase, Alternate, Twinkle, and Wave, with speed, brightness, and bulb color. Bulbs can be hidden on any frame.
- **Night and Day modes** that change the sign and its surroundings as well as the controls.
- **A separate output window** that shows only the sign and follows your edits live.

![Art Deco, Streamline, Drive-In, and Art House frames](screenshots/frames.png)

## Using a Second Display

1. Click **Open Output Window**. If nothing opens, allow pop-ups for the page.
2. Drag the new window to your second display.
3. Double-click it for full screen. Press Esc to leave.

Keep designing in the first window. The output updates as you type.

## Sending a Sign

Click **Copy Link** (**Share Link** on a phone) and paste it into a message. When someone opens it, your sign lights up bulb by bulb. They can tap to skip ahead.

The text and settings are inside the link itself, so anyone who has it can read them. Editing the design later does not change a link you already sent.

## Changing Messages

Click **Add Message** to give a sign up to three messages, such as "Big News" and then "We Are Getting Married". They change in links, full screen, and the output window. Letters are swapped one at a time, and **LED Dot** scrolls sideways.

**Hold Time** sets how long each message stays. Turn off **Start Over After The Last** to stop at the final one. While you edit, the sign stays on the message you are working on. Click **Preview Messages** to watch them once.

## Countdown

Turn on **Count Down On The Board** and set **Ends At**. The time left appears under your lines, and the last ten seconds fill the board. At zero the sign changes to the words in **Then Show**, such as "Happy New Year".

With **Fireworks At Zero** on, fireworks go up behind the sign for about 25 seconds. Click **Preview Fireworks** to see them now. They do not play on devices set to reduce motion.

It works in links too. Everyone reaches zero at the same moment, even in another time zone, as long as their device's clock is right.

## Snow

Set **Weather** to **Snow** and it falls around the sign, in links and saved images too. The Christmas sample already has it on. On devices set to reduce motion, the flakes stay still.

## Save an Image

Click **Save Image** to make a PNG picture of the sign. Pick **Wide**, **Square**, or **Tall**, then save or copy it. On a phone you can share it straight to an app.

The picture shows the sign as it is now, with every bulb lit. A countdown stays at the time you made the image.

## Airport

![Airport departures board](screenshots/airport.png)

The **Airport** frame is a departures board with its own columns and a clock. Type `/` with a space on each side to fill them: `19:00 / Paris / A12 / On Time`. The order is Time, To, Gate, Status. A line without `/` runs across the board. Click **A** beside a line to make its status stand out.

Reader board styles, letter tilt, and lights are not used here. Your choices return when you pick another frame. For a ready-made board, click **Load Airport Sample** or load [airport.json](samples/airport.json).

## Ballpark

![Ballpark scoreboard](screenshots/ballpark.png)

The **Ballpark** frame is a hand-operated scoreboard. Type `/` with a space on each side, then a number: `Emma Turns / 30`. For a full game, type the team, the innings, then runs, hits, and errors: `Home / 1 0 4 / 5 8 0`. A line without `/` is hung letter by letter. Click **A** beside a line for red plates.

Reader board styles are not used here. Lights and letter tilt are. For a ready-made board, click **Load Ballpark Sample** or load [ballpark.json](samples/ballpark.json).

## Jazz Club

![Jazz Club neon signs on a brick wall](screenshots/jazz.png)

The **Jazz Club** frame puts your theater name on a vertical neon sign. Up to ten characters stack letter by letter, and a longer name runs down the sign on its side. All reader board styles and lights work here.

## Pub

![Pub front with a chalkboard](screenshots/pub.png)

The **Pub** frame has gold lettering over a chalkboard. Lines are written in chalk, with upper and lower case as you type them. Click **A** beside a line for red capitals. **Letter Tilt** slopes each line. Reader board styles are not used here. Lights are.

## Carnival

![Striped carnival tent with rows of bulbs](screenshots/carnival.png)

The **Carnival** frame is a striped tent with a Ferris wheel behind it. The name is set in poster capitals that rise to an arch. All three reader boards and all light settings work here.

## Save As A Video

Click **Save Video**, pick a shape, and click **Make Video**. The sign lights up from the dark and plays its messages. The video has no sound and is usually 8 to 20 seconds long.

The browser records the sign as it plays, so keep the page in front until it finishes. The file is an MP4 in current versions of Chrome and Safari. A browser that cannot record MP4 makes a WebM file, which some apps do not accept.

With a countdown on, **End With The Last Ten Seconds** records the final seconds, the ending, and the fireworks, even if the real moment is days away. Turn it off to record the time left right now.

## New Year Sample

Click **Load New Year Sample** for a sign that counts down to midnight on your next January 1, then sets off fireworks. Everyone who opens your link reaches zero at the same moment as you.

## Christmas Sample

Click **Load Christmas Sample** at the bottom of the controls, then change the words to suit your party. The same design is also available as a file: [xmas-party.json](samples/xmas-party.json).

## Using a Phone

Tap **Full Screen**, then turn the phone sideways. To leave, tap the sign and then **Exit Full Screen**.

## Tips

- Double-click the sign in either window for full screen.
- Click a line on the sign to edit it.
- Click **+** at the left edge of a line to insert a new line above it, or press Shift+Enter to insert one below.
- The sign also lights up from dark when you go **Full Screen**. This does not play in the output window, or on devices set to reduce motion.
- Click **Help** for instructions in English or Japanese.
- Press Enter to move to the next line, or to add one after the last.
- Click **A** beside a line to switch it to red letters.
- Your design is saved in your browser. Nothing is uploaded.
- Click **Save Design** to keep the text and settings as a JSON file. Chrome and Edge let you choose the folder; other browsers use their download settings.
- Click **Load Design** to open a saved file. It replaces the current design, so you are asked to confirm first.

## Running It Locally

Download `index.html` and open it. There is nothing to install or build, and it works offline. It works in desktop and phone browsers.

## Fonts

These fonts are embedded in `index.html`:

- SIL Open Font License 1.1: Limelight, Berkshire Swash, Bebas Neue, Jost, Barlow Semi Condensed
- Apache License 2.0: Yellowtail, Fontdiner Swanky

## License

[MIT](LICENSE). The embedded fonts keep their own licenses, listed above.
