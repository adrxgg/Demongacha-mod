# DemonGacha Mod

A userscript that adds a small control panel to [demongacha.com](https://demongacha.com/) for opening packs, redeeming codes, claiming event rewards, and viewing your latest pulls.

> **Unofficial.** This is a fan-made script and is not affiliated with the site. It talks to the site's own API using your logged-in session. Automating actions may go against the site's rules, so read its Rules page and use the automation toggles at your own risk.

## Features

- **Open packs:** one click opens all your stored packs (including bonus packs).
- **Stored packs card:** shows how many packs you have, the cap, and any bonus packs.
- **Last pull viewer:** lists the cards from your most recent open, best rarity first, with holo and new tags when the card data includes them. It also keeps a running rarity tally.
- **Codes:** redeem the built-in codes with one click, or type a custom code.
- **Friends tracker:** shows your invite progress and copies your invite link.
- **Automation toggles** (saved between visits):
  - Auto-open new packs (checks every 2 seconds)
  - Auto-claim reindeer gifts
  - Auto-claim quest packs
- **Session stats:** total packs and cards opened.
- **Panel:** draggable by its header, starts minimized as a small pill, and expands when you click it.

## Install

1. Open demongacha.com and log in.
2. Right-click anywhere on the page and choose **Inspect**.
3. Click the **Console** tab in the window that opens.
4. Paste the whole script and press Enter.

The panel appears in the bottom-right corner as a small "DemonGacha Mod" pill. Click it to expand.

**Notes:**

- Firefox blocks pasting at first. Type `allow pasting` in the console, press Enter, then paste the script.
- Safari only shows **Inspect** after you turn on **Settings > Advanced > Show features for web developers**.
- Keyboard shortcuts also work: `F12` (or `Fn` + `F12` on some laptops), or `Ctrl` + `Shift` + `J` (`Cmd` + `Option` + `J` on Mac) in Chrome and Edge.
- Phone and tablet browsers don't have a console, so this method doesn't work on mobile.
- This lasts until you reload the page, so you'll need to paste it again each visit. If you paste it a second time without reloading, refresh the page first, because the script won't load twice.

## Usage

| Control | What it does |
| --- | --- |
| **Open packs** | Opens every pack you have stored |
| **Redeem known codes** | Tries the built-in codes |
| **Custom code** + **Redeem this code** | Redeems a code you type (Enter also works) |
| **Copy link** | Copies your invite link |
| **Toggles** | Turn auto-open and auto-claim on or off |
| **–** / **+** or click the pill | Minimize or expand the panel |

## Settings and data

The script stores two items in your browser's `localStorage`, nothing else, and sends nothing anywhere except the site's own API:

- `dgg:cfg`: your toggle settings
- `dgg:stats`: your pack and card counters and rarity tally

To reset them, clear those keys or your site data for demongacha.com.

## Troubleshooting

- **Panel doesn't appear:** make sure you're on `https://demongacha.com/` and you pasted the whole script. If you pasted it earlier in the same tab, refresh first.
- **"Not logged in":** log in on the site, then reload.
- **"Nothing stored":** wait for your pack timer or redeem a code.
- **Last pull shows "Card" or no tags:** the viewer reads card fields by best-guess names. After a pull, open the console and look for the `[DemonGacha Mod] first card` line, or inspect `demongachaLast`, to see the real field names.
- **Codes say they're already used or invalid:** the built-in list is fixed in the script. Edit the `CODES` array near the top to add new ones.

## Customizing

- **Codes:** edit the `CODES` array near the top of the script.
- **Auto-open speed:** change the `2000` (milliseconds) in the auto-open interval near the bottom. Going lower sends requests more often and may get you rate-limited.
- **Colors and layout:** all styling is in the `<style>` block inside the script.
