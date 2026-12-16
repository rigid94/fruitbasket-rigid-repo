# FruitDabs

Control a Puffco Peak Pro from the in-game phone in GTA VI on a jailbroken PS5, over the PS5's own Bluetooth. No dongle and no real phone in between. A FruitBasket app.

*The app's About page, a screenshot from the PS5.*

## Based on puffco-ps5 by bennyshoes420

FruitDabs is a fork of puffco-ps5 by bennyshoes420. The original app is theirs: the whole Bluetooth stack (raw HCI on the PS5's controller, pairing, GATT), the Lorax protocol client, the PC simulator the tests run against, and the first phone screens. Their commits are kept at the start of this repository's history.

It has grown far enough from the original (profile editing, light colors, several Puffcos, shortcuts and more, listed under What FruitDabs adds) that it now carries its own name, so the two are not mistaken for each other in the FruitBasket store. If you want the original, or the all-in-one build that bundles the app into FruitBasket, get it from their repository.

Not affiliated with Puffco, Rockstar Games, Take-Two or Sony. "Puffco" and "Peak Pro" are named only to say what the app works with.

## Installing

Send install-fruitdabs.elf from the latest release to the console's ELF loader (port 9021) with FruitBasket 0.3.0 or newer running. It takes one of FruitBasket's app slots.

Do not run it next to puffco-ps5's Puffco app, or next to another PS5 Bluetooth payload (GhostTooth, HearBridge, BlueV...). Only one program can drive the Bluetooth controller the app uses.

## First pairing (once)

1. Turn off Bluetooth on your real phone, or close Puffco's own app, so the Peak Pro advertises.
2. Put the Peak Pro in pairing mode: hold its button about 6 seconds, until it pulses blue.
3. On the in-game phone: FruitDabs > Scan & connect, then pick your Puffco from Puffcos in range.

The console keeps the Puffco's key. From then on the app reconnects by itself when it starts and whenever the Puffco comes back in range.

## Using it

Tab · What's there
Home · Status, what the Puffco is doing (Ready / Heating up / Ready to dab / Finishing), temperature, time left. Start heat cycle, Boost, Stop, Scan & connect
Device · Name, battery (with charging), firmware version, chamber, lifetime dabs and how many since the app started. Switch °F / °C, Shortcuts on / off
Profiles · The profile in use, and the four on the Puffco, each a row with its name, temperature and time: choose one to switch to it. Edit profiles
Settings · Stealth mode, brightness, lantern on / off and its color. Switch Puffco, Disconnect, Forget this Puffco, Power off

- When the Puffco reaches temperature the game shows a Ready to dab notification, with the phone open or put away (the PS5's own popup if FruitBasket's game notifications are off).
- A battery at 15% or less gets one Time to charge it notification per discharge.
- Scan & connect opens Puffcos in range at once: it says it is scanning, then lists the Puffcos it heard, the strongest signal first, with a row to scan again. Back out without picking and the app returns to the Puffco in use.
- Switch Puffco (Settings) does the same while connected. The app remembers up to four Puffcos it has paired with (the list says Paired), so going back to one needs no pairing mode. Forget this Puffco drops only the one in use.
- Edit profiles (Profiles): step through the four profiles with Left / Right, change the temperature (400-620 °F, in steps of 5 °F or 2 °C) and the time (0:15-2:00, in steps of 5 s) the same way, and rename one with the PS5 keyboard. Color steps through ten colors for the profile's light. Nothing is written until Save to the Puffco, and leaving the page drops what wasn't saved. A save waits for a running heat cycle to end.
- A profile whose light is a mood light from Puffco's app shows Mood light. Saving a color over it sets every color of that mood light to the one you picked; put the mood light back from Puffco's app.
- Lantern color (Settings): Left / Right steps through the same colors and writes each one at once.
- Shortcuts (Device, off until you turn them on), for when the phone is put away: press the left stick in and hold one more button, nothing else, for a second. L3 + Square starts a heat cycle, L3 + Circle stops it and L3 + Cross boosts. They need a game version FruitBasket's address table covers.
- Power off asks for a second press within 3 seconds.
- Time left is an estimate. The Peak Pro doesn't report it, so the app counts down the profile's time from when the cycle reaches "Ready to dab".

## If something's off

Status · Meaning / fix
*No Bluetooth access (see the log)* · The app couldn't open the PS5's Bluetooth controller. It retries for half a minute; check the log
*Bluetooth went away, opening it again* · The controller's handle went stale (seen after the console sat idle). The app opens it again by itself
*No Puffco found. Wake it, then retry* · Press its button so it's awake (pairing mode the first time), then Scan & connect
*Pairing needed: hold the button till it pulses blue* · The Puffco wants a pairing: pairing mode, then Scan & connect
*Couldn't connect to the Puffco* · Out of range or asleep. If it was paired before, the app keeps retrying
*Not a Peak Pro? (no Lorax service)* · It connected to something that isn't a Peak Pro. Forget this Puffco and scan again
*The Puffco refused the unlock* · Older Puffco firmware may use another unlock key; the log says more

Logs, over FTP: /data/fruitbasket/apps/fruitdabs/fruitdabs.log (the app), bt.log beside it (every Bluetooth step and every device each scan heard) and /data/fruitbasket/phoned/phoned.log (FruitBasket).

The pairing keys are kept in settings.txt in the app's folder, in plain text, readable by anything on the console.

## What FruitDabs adds

On top of puffco-ps5 1.0.3:

- Finds a Puffco by its Bluetooth company id, whatever its owner named it.
- Several Puffcos: a list of the ones in range, up to four remembered pairings, switching between them.
- The Profiles tab: all four profiles with name, temperature and time, switching, and an editor for temperature, time, name and light color.
- Lights: lantern color, brightness as one Left / Right row.
- Notifications: ready to dab, low battery, and what a shortcut did.
- Shortcuts for when the phone is put away, °F / °C, this session's dab count, firmware shown as letters.
- Recovers when the Bluetooth controller can't be opened or its handle goes stale.
- Its own home icon, which the game also shows on the app's notifications.

## How it works

- Bluetooth: the PS5's wireless chip is one USB device with two controllers. Controller 1 is the DualSense and is never touched. The app talks raw HCI to controller 0, the layout GhostTooth documented. It never sends HCI Reset and never detaches the kernel driver, which keeps polling the same pipes and takes some packets; the app keeps reads queued and retries every step, and it checks the USB descriptor shows exactly that two-controller chip before sending anything.
- Pairing: LE legacy "Just Works" with bonding. The long-term key is kept in the app's settings, so reconnects only re-encrypt.
- Puffco control: the Lorax protocol, with the unlock, paths and units taken from PuffcoBLE's working client.

## What is tested

- On a PS5 (GTA VI 01.002.001, FruitBasket 0.3.1) with two Peak Pros: scanning, pairing, reconnecting, choosing and switching between the two, a heat cycle with its notifications, the Profiles tab, a profile's color and the lantern color.
- On a PC (make test): the whole Bluetooth stack against a simulated PS5 controller and Peak Pro, including packets the kernel takes, a lost connection, a stale link, a forgotten pairing, a controller handle that goes stale, and both forms a Peak Pro keeps its lights in. AES-128 and the pairing math match the FIPS-197 and Bluetooth Core spec test vectors.
- Only in the simulator so far: a color write to a Peak Pro that keeps its lights as lamp programs, and the automatic reopen of a stale controller handle. Not tried at all on a console: the low battery notification and the rename keyboard.

## Building

Needs Docker and FruitBasket's source (v0.3.0) next to this folder as ..\FruitBasket, or FRUITBASKET set to it.

Without Docker: the PS5 payload SDK v0.50, clang/lld 18, and Python 3 with numpy and Pillow, then make, make release, make test.

## What is in here

·
app.c, layout.py · the phone's pages, the notifications and the shortcuts
puffco_link.c · scanning, connecting, pairings, and every read and write to the Puffco
ble/ · raw HCI on the PS5's controller, pairing (SMP), GATT, AES-128
lorax/ · Puffco's Lorax protocol
tests/ · the simulated controller and Peak Pro, and the tests that run against them
tools/make_icon.py · draws icon.png (our own drawing)

## Credits

- The original app: puffco-ps5 by bennyshoes420, GPLv3. FruitDabs is a fork of it.
- FruitBasket and its SDK: hadobedo / Nicks_Works, GPLv3.
- Lorax protocol details, as credited by puffco-ps5: PuffcoBLE by Fr0st3h, and puffco-peak-control by magikh0e. Battery and target paths cross-checked against puff-studio and puffco-py by SoyMilkIsOk.
- PS5 Bluetooth controller layout: GhostTooth's published notes.
- PS5 payload SDK: ps5-payload-dev/sdk.

## License

GPL-3.0, the same as puffco-ps5 and FruitBasket (see LICENSE).

Changes from puffco-ps5 1.0.3 (December 2026): renamed to FruitDabs with its own slug and icon, moved out of the FruitBasket tree into a repository of its own that builds against FruitBasket's SDK, and the additions listed above.
