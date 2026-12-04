# Leo and His Lucky Fin

A talking piano book for Leo, about age 2 to 4. It runs in the browser, can be added to a home screen, and works offline after it has been opened once.

Leo’s right hand has all five fingers. His left hand, the Lucky Fin, has a thumb and a pinky. The app only asks the Lucky Fin for those two fingers. Songs can be switched to right-hand only in the grown-up page.

The best way to play is a real keyboard, plugged in with a USB cable, in **Chrome or Edge**.

## Open the app

On an Android tablet, open **Chrome** and go to the app’s address. Tap the Chrome menu (the three dots) and choose **Install app** or **Add to Home screen**.

On a computer, open **Chrome or Edge**.

Open it once while you have internet. After that, the home-screen icon can open it without wifi.

A grown-up opens Settings by pressing and holding the **Grown-ups** button for about one second.

## Connect a keyboard with a USB cable

This is the sure way. It works with:

- **Donner N-25** (USB, no speaker)
- **The ONE 61** (USB, and Bluetooth — use the cable first)
- **POGOLAB roll-up 61** (USB)
- **Vangoa 61 light-up** (USB)

### On an Android tablet

1. Use Chrome. Firefox on Android cannot see a keyboard.
2. You need the cable that came with the keyboard. If that plug does not fit the tablet, add a **USB-C OTG adapter**. OTG means the tablet can talk to the keyboard. A charge-only adapter will not work. Adapters that say “OTG” or “data” are the right kind.
3. Turn the keyboard on. The Donner turns on from the cable. The ONE, the POGOLAB, and the Vangoa usually have their own power switch.
4. Plug the keyboard into the adapter, and the adapter into the tablet.
5. Open this app. Tap **Connect a keyboard**.
6. If the tablet asks “Allow Chrome to access …” tap **Allow**. If a list appears, tap the keyboard’s name.
7. The top of the screen should say **Keyboard** and the keyboard’s name. Press one key. The same color should light up.
8. Turn the tablet’s volume up with the buttons on the side. Chrome may ask for permission again the next time you plug the keyboard in. That is normal.

The Donner’s own instructions say a plain charge cable is not enough to power it from a phone or tablet. If the Donner stays dark, use a USB-C OTG adapter between the tablet and the keyboard’s cable.

If no name appears: unplug the cable, tap **Connect a keyboard**, and plug it in again. Try another cable. Some cables only charge.

### On a computer (Windows, Mac, or Chromebook)

1. Open Chrome or Edge.
2. Plug the keyboard into a USB port. If the computer only has oval USB-C ports, use a USB-C adapter or the keyboard’s USB-C cable.
3. Open this app. Tap **Connect a keyboard**. Tap **Allow** if the browser asks.
4. Press a key. The matching color should light up.

These keyboards should not need a driver disk. If Windows asks to install a driver, you can cancel and try the key again.

On a Chromebook, use the USB cable. You may need a USB-C adapter.

## If the keyboard has no speaker

The **Donner N-25 has no speaker**. The app plays the piano sound. Leave **Play a piano sound when a key is pressed** turned on (that is the usual setting) and turn the tablet or computer volume up.

The ONE and the Vangoa have their own speakers. If you hear two pianos, a grown-up can hold **Grown-ups** and turn that piano sound off, or turn the keyboard’s volume down.

The lights on The ONE and the Vangoa follow those keyboards’ own apps and songs. This book lights the keys on the screen. It cannot steer those built-in lights.

## The Donner’s octave button

The Donner has 25 small keys, so it cannot show every note at once. Leo needs the low notes for the booms and the shark, and middle C for the songs.

Open **Connect a keyboard** (the test page). Play the key you think is middle C. The page should say **Middle C, Pip’s home**. If it says the note is too high or too low, press the Donner’s **Octave** button and nudge the little joystick until middle C lines up. Middle C is the red key with the little house.

## Bluetooth, for The ONE

The Donner, the POGOLAB roll-up, and the Vangoa connect with a cable. They do not use Bluetooth.

The ONE says it has Bluetooth MIDI. A cable is still the sure way, because Chrome does not always see a Bluetooth keyboard.

To try Bluetooth on an Android tablet:

1. Turn the keyboard on and turn its Bluetooth on.
2. Open the tablet’s **Settings**, then **Bluetooth**. See if “The ONE” or a MIDI name appears. Tap it if it does.
3. Open this app in Chrome. Tap **Connect a keyboard**.
4. If the keyboard is in the list, tap it and tap Allow. Press one key.

If the name never appears in that list, Chrome cannot use it over Bluetooth. Plug in the USB cable. Pairing inside The ONE’s own app is for that app. This book does not need The ONE app.

On a Windows computer or a Chromebook, use the USB cable. Bluetooth MIDI rarely shows up in Chrome there.

On a Mac, Chrome or Edge can sometimes see a Bluetooth MIDI keyboard after it is paired in the **Audio MIDI Setup** app (the Bluetooth button in that app). If it does not appear, use the USB cable.

## The microphone, and the keys on the screen

The colored keys on the screen always work. Leo can tap them.

The microphone is a backup for a keyboard that makes its own sound. It is a poor fit for the Donner, because the Donner makes no sound for the microphone to hear.

Tap **Use the microphone** and tap Allow. Play one note at a time, with the keyboard’s speaker on. If it misses notes, a grown-up can move **Listening sensitivity**. Talking in the room can confuse it.

## How a lesson goes

The glowing key is the one to press. The app says the color and which finger, for example “Press the red C with your thumb.” A different key still makes a sound. The app says which color to try. It does not scold.

The right hand plays the tunes, with the thumb on middle C. The Lucky Fin plays the low booms (pinky on low red C, thumb on low blue G) and the shark game (pinky on yellow, thumb on green).

**Right hand only**, in the grown-up page, skips the Lucky Fin. The shark game and the booms then use the right hand.

Stars are saved on this tablet or computer. The grown-up page has a chart.

## Privacy

Leo’s playing stays on this device. The microphone is used only to guess which key was pressed. It is not recorded and it is not sent anywhere. There is no account. The talking voice is the tablet or computer’s own voice, not a service we run. If it is silent, check the volume, and check that Talking is on. Android may ask you to install a voice the first time, under the tablet’s Settings, Language or Text-to-speech.

## A short note about iPad

Safari on an iPad cannot see a USB keyboard. For a real keyboard, use an Android tablet or a computer with Chrome or Edge. The on-screen keys work in Safari.

## If you are helping set this up on a computer

```bash
npm install
npm run dev
```

Open http://127.0.0.1:8741

```bash
npm test
npm run build
```

`npm test` checks the lessons, the Lucky Fin finger rules, and the pitch detector.

`npm run build` writes two things:

- `dist/` is the site to publish. Asset paths are relative, so the folder can go on GitHub Pages, including a project site such as `https://yourname.github.io/lucky-fin/`. It includes the manifest and the service worker, so Chrome on Android can install it to the home screen.
- `dist-offline/index.html` is one file with the pictures and the code inside it. Serve it over http or https. Opening it by double-clicking usually blocks the keyboard.

On a computer you can also tap the letter keys: A S D F G H are middle C D E F G A, and Z X C V are the low boom and shark notes. That is only a stand-in for the real keyboard.
