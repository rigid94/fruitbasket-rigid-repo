# fruitbasket-rigid-repo

rigid94's apps for the phone in GTA VI, as a source for [FruitBasket](https://github.com/hadobedo/FruitBasket) on a
jailbroken PS5.

## Add it to FruitBasket

Add this line to `/data/fruitbasket/sources.txt` on the console (over FTP, for example), below whatever is there:

```
https://github.com/rigid94/fruitbasket-rigid-repo
```

Then open FruitBasket on the phone. The apps show up in its list next to the ones from the default source.

## Apps

| package | app | what it does | license |
| --- | --- | --- | --- |
| `discord` | [Fruitcord](https://github.com/rigid94/Fruitcord) | Unofficial Discord client. Signs in as a bot you make | GPL-3.0 |
| `freebies` | [FruitFreebies](https://github.com/rigid94/FruitFreebies) | Free stuff near you, from Trash Nothing. Needs your own API key | GPL-3.0 |
| `fruitchess` | [Fruit Chess](https://github.com/rigid94/FruitChess) | Chess on Lichess, played with the controller | GPL-3.0 |
| `fruitdabs` | [FruitDabs](https://github.com/rigid94/FruitDabs) | Controls a Puffco Peak Pro over the PS5's Bluetooth. A fork of [puffco-ps5](https://github.com/bennyshoes420/puffco-ps5) by bennyshoes420 | GPL-3.0 |
| `fruitscape` | [FruitScape](https://github.com/rigid94/FruitScape) | Old School RuneScape: shows RuneLite from your own Windows PC, which runs a small host program | GPL-3.0 |
| `fruitsurf` | [FruitSurf](https://github.com/rigid94/FruitSurf) | Small web browser (NetSurf) with ad block and MP4 video. No JavaScript | GPL-2.0 engine with GPL-3.0 SDKs: see its README |
| `fruittube` | [FruitTube](https://github.com/rigid94/FruitTube) | Unofficial YouTube player | GPL-3.0 |

### New: FruitScape

<img src="https://raw.githubusercontent.com/rigid94/FruitScape/v0.1/icon.png" width="96" alt="FruitScape icon">

![Old School RuneScape in FruitScape on the GTA VI phone](https://raw.githubusercontent.com/rigid94/FruitScape/v0.1/docs/on-the-phone.jpg)

Each app's source is in its own repo, tagged per release.

## How it updates

The [update workflow](.github/workflows/update.yml) runs hourly. It reads the latest GitHub release of every app in
[`mirrors.json`](mirrors.json) and writes `Packages` and `apps/` with FruitBasket's own `repo.py`. Don't edit those by
hand. To add an app, add its line to `mirrors.json`.
