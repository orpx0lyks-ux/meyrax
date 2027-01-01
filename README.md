<p align="center">
  <img src="images/banner.webp" alt="MEYRAX, Guardian Arsenal: the Windows companion for Destiny 2" width="100%">
</p>

<p align="center">
  Your vault, builds, raids, dungeons, Trials and stats in one place.
</p>

<p align="center">
  <a href="https://github.com/orpx0lyks-ux/meyrax/releases/latest"><img src="images/download.png" alt="Download for Windows" width="260"></a>
</p>

<p align="center">
  <b>Free</b> · Windows 10 and 11 · 7 languages
</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#install">Install</a> · <a href="#your-data">Your data</a> · <a href="#something-wrong">Help</a> · <a href="#credits">Credits</a>
</p>

<p align="center">
  <img src="images/dashboard.webp" alt="The dashboard: an animated Arc Warlock in 3D, reset countdowns, activity performance and the vault" width="100%">
  <br><sub>Screenshots show a demo account.</sub>
</p>

## Features

### <img src="images/layout-dashboard.svg" alt="" width="22" align="top"> Your Guardian and your gear

- **Dashboard**: your Guardian in 3D, animated to match its class and subclass, ready for a photo, reset countdowns in your local time, activity performance, vault, favorite build and postmaster. Move, resize or hide the panels, and choose your own quick actions.
- **Seven themes**: the original gold, plus Void, Solar, Arc, Stasis, Strand and Prismatic.
- **Windows alerts**: postmaster almost full, Xûr, wishlist items and the weekly reset, even with the window closed if you keep MEYRAX next to the clock.
- **Vault**: every character next to the vault. Drag and drop to move items, filter by typing (`range>60`), spot duplicates and compare up to four items. **Clean up** suggests what you can dismantle, and why. Recent items come with advice too.
- **PvE endgame tier list**: your weapons and exotics matched with the community spreadsheet *Destiny 2: Endgame Analysis* by @theaegisrelic.
- **Collections and wish list**: see what you are missing, and get notified when a roll you want shows up on your account.

<table>
  <tr>
    <td width="50%"><img src="images/vault.webp" alt="The vault next to every character"></td>
    <td width="50%"><img src="images/tier-list.webp" alt="The community tier list for auto rifles"></td>
  </tr>
  <tr>
    <td align="center"><sub>Vault</sub></td>
    <td align="center"><sub>PvE endgame tier list</sub></td>
  </tr>
</table>

### <img src="images/layers.svg" alt="" width="22" align="top"> Builds

- **My builds**: create, compare, share and equip complete builds. During an activity, MEYRAX brings the pieces to your character and equips them once you are back in orbit or in a social space.
- **Optimizer**: find the best armor combinations for your stat goals, exotic, set bonuses and subclass.
- **Gunsmith**: assemble a weapon piece by piece and watch its stats change.

<table>
  <tr>
    <td width="50%"><img src="images/optimizer.webp" alt="Armor combinations suggested by the optimizer"></td>
    <td width="50%"><img src="images/gunsmith.webp" alt="A weapon assembled perk by perk"></td>
  </tr>
  <tr>
    <td align="center"><sub>Optimizer</sub></td>
    <td align="center"><sub>Gunsmith</sub></td>
  </tr>
</table>

### <img src="images/swords.svg" alt="" width="22" align="top"> Activities

- **Raids and dungeons**: completions, times, success rate and progress over time.
- **Trials**: a full player card side by side with two other players, filled automatically with your in-game fireteam.
- **Session report**: time played, wins, best run and gear received, shown once you close the game.
- **History and players**: every match with its report. Look up and follow other players.
- **Calendar, Xûr, checkpoints and Riven's wishes**: the week at a glance, Xûr's offers, checkpoint bots, and all the wall combinations for Last Wish.

<p align="center">
  <img src="images/raids.webp" alt="Raid clears, times and recent runs" width="100%">
  <br><sub>Raids</sub>
</p>

### <img src="images/puzzle.svg" alt="" width="22" align="top"> Extras, off by default

- **Discord**: show the activity you are playing on your profile.
- **Stuttering on Steam**: set up [D2SteamFix](https://github.com/d2checkpoint-com/D2SteamFix) from the Settings. It blocks the Steam overlay while you play. Requires version 2.10.0 or later.

## Install

1. Download `MEYRAX_…_x64-setup.exe` from the [latest release](https://github.com/orpx0lyks-ux/meyrax/releases/latest).
2. Run it. If Windows shows "Windows protected your PC", follow [the steps below](#windows-protected-your-pc).
3. In MEYRAX, open **Settings**, then **Bungie accounts**, and click **Sign in**.

> [!TIP]
> MEYRAX tells you when a new version is out, and installs it when you click. Each update is signed, and MEYRAX refuses any file that does not match its signature.

MEYRAX is available in English, French, German, Spanish, Italian, Brazilian Portuguese and Russian. Change the language, and choose a 12-hour or 24-hour clock, in **Settings**, **Language and time**. German, Spanish, Italian, Portuguese and Russian have not been proofread by native speakers yet: corrections are welcome in the [issues](https://github.com/orpx0lyks-ux/meyrax/issues).

### Windows protected your PC

Windows shows this blue window for apps it does not know yet. MEYRAX has no paid Windows certificate, so its publisher appears as unknown. The message does not mean that a virus was found.

1. Click **More info**.
2. Check that the app name starts with `MEYRAX_` and ends with `_x64-setup.exe`.
3. Click **Run anyway**.

Your browser may also warn you when the download ends. In that case, choose **Keep**.

**Check the file before you run it**

- Download MEYRAX only from the [releases page](https://github.com/orpx0lyks-ux/meyrax/releases) of this repository.
- Compare its fingerprint. GitHub shows a `sha256` code next to the installer on the release page. In PowerShell, open the download folder and run:

  ```powershell
  Get-FileHash .\MEYRAX_*_x64-setup.exe
  ```

  Both codes must be identical, apart from upper and lower case. If they differ, delete the file and download it again.
- You can also scan the file with your antivirus.

> [!NOTE]
> On some Windows 11 PCs, Smart App Control blocks unknown apps and offers no **Run anyway** button. Turning it off lowers the protection of the whole PC, so we do not recommend doing it just for MEYRAX.

## Your data

> [!IMPORTANT]
> You sign in on Bungie's website. **MEYRAX never sees your password.**

- Your access tokens are kept in Windows Credential Manager. When you sign in, and when your access is renewed, they pass through the MEYRAX sign-in page, which does not store them.
- Your vault, builds and history are saved on your PC and stay readable offline.
- MEYRAX only moves, equips or locks an item when you ask it to.

## Something wrong?

[Open an issue](https://github.com/orpx0lyks-ux/meyrax/issues) with your MEYRAX version, what you did and what happened. Issues are public, so do not post anything private.

## Credits

- Game data and images: [Bungie.net API](https://github.com/Bungie-net/api).
- Tier list: *Destiny 2: Endgame Analysis* by @theaegisrelic.
- Steam overlay fix: [D2SteamFix](https://github.com/d2checkpoint-com/D2SteamFix) by d2checkpoint.com.

---

<p align="center">
  <img src="images/logo.svg" alt="" width="40">
  <br><sub>MEYRAX is not affiliated with or endorsed by Bungie. Destiny is a trademark of Bungie, Inc.</sub>
</p>
