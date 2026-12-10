> **This guide was brought to you by Future @I LLC — [futureati.app](https://futureati.app)**

# Switch Atmosphere Update Bible

How an unpatched Nintendo Switch (V1, 4 GB RAM) was updated from **Atmosphere 1.12.0** to **Atmosphere 1.12.2**, with **hekate 6.5.5 / Nyx 1.9.5**, from a Windows 11 PC, without erasing anything else on the SD card. It covers every version involved, everything that failed and why, what worked and why, and the reason the update was needed: **the memory squeeze that appeared after Nintendo's firmware 23.0.0 and made extra features impossible to run while playing *The Legend of Zelda: Breath of the Wild***.

Date of the work: 2026-12-10 (the latest releases as of that day were Atmosphere 1.12.2 and hekate 6.5.5, both released 2026-11-11).

**How to read this guide:** every statement is tagged. **VERIFIED** means it was measured on the real card/PC (file hashes, driver state, Windows logs). **FROM RELEASE NOTES** means it comes from the projects' own published notes. **REPORTED** means the owner told us. **UNKNOWN / UNTESTED** means nobody checked. Nothing here is guessed. File hashes for every claim are in [EVIDENCE.md](EVIDENCE.md).

> **Use at your own risk.** Only change a console you own. Keep a backup before every step (this guide does). Running custom firmware online can get a console banned by Nintendo; this guide did not test that either way. This is a personal record, not an official guide of Atmosphere, hekate or Nintendo, which are separate projects.

---

## 1. The problem that started it

**REPORTED:** The owner plays *Breath of the Wild* on an unpatched Switch V1 with 4 GB of memory. After Nintendo's most recent system update, there was too little memory to load extra features (additional background modules) while playing, and the owner wanted the newest Atmosphere to fix that.

**FROM RELEASE NOTES (Atmosphere 1.12.0, 2026-09-27):** support for firmware **23.0.0** was added, with this warning: *"As a result of changes made to Nintendo's software in 23.0.0, there is even less memory available for custom system modules."* The memory the Atmosphere team could take from the applet pool shrank by more than 7 MB, the browser applets (e.g. the eShop) crashed without extra patches, and with those patches **the amount available for custom system modules was only about 16 MB**.

**FROM RELEASE NOTES (Atmosphere 1.12.1, 2026-10-16):** the browser-applet patches were redesigned, and *"Thanks to these changes we can now provide **40 MB** for custom system modules once again."* 1.12.2 (2026-11-11) keeps that and adds basic support for firmware **23.5.0**.

**Why this is the owner's problem:** Atmosphere "custom system modules" (sysmodules) are the background programs that run all the time, such as overlays, clock tools and plugin loaders. Every one of them has to fit inside that shared budget. 16 MB leaves little room; 40 MB is much more. A 4 GB Switch has no spare memory to give back.

**UNTESTED:** whether *Breath of the Wild* now runs with the owner's extra features. The files were updated and verified, and the owner reported the final step worked; booting into Atmosphere 1.12.2 and the version shown on screen were not recorded, and the memory result still needs a play test (see section 8).

---

## 2. Every version involved

### Before the update (what the SD card actually had)

| Component | Version | How we know |
|---|---|---|
| Atmosphere (`package3`, `stratosphere.romfs`) | **1.12.0** (2026-09-27) | **VERIFIED:** byte-for-byte match with the official 1.12.0 zip. Compared against the last 14 releases; only 1.12.0 matches. |
| Homebrew Loader `hbl.nsp` | 2.4.5 | **VERIFIED:** identical in every release from 1.10 to 1.12.2 |
| Homebrew menu `hbmenu.nro` | 3.6.1 | **VERIFIED:** identical in every release from 1.10 to 1.12.2 |
| `daybreak.nro`, `haze.nro`, `reboot_to_payload.nro` | the 1.12.0 builds | **VERIFIED** by hash |
| hekate payload file on the card root | 6.5.4 (`hekate_ctcaer_6.5.4.bin`) | **VERIFIED:** equals the official 6.5.4 digest |
| hekate's Nyx GUI (`bootloader/sys/nyx.bin`) | older than 1.9.5 (exact number **UNKNOWN**) | **VERIFIED:** hekate 6.5.5 reported "old nyx gui found" against it |
| Console firmware (HOS) | **UNKNOWN** | not read from the console |

### After the update

| Component | Version | Notes |
|---|---|---|
| Atmosphere | **1.12.2** (2026-11-11) | zip digest `57d0019f…` verified against GitHub |
| `hbl.nsp` / `hbmenu.nro` | 2.4.5 / 3.6.1 | unchanged |
| `daybreak.nro`, `haze.nro`, `reboot_to_payload.nro` | the 1.12.2 builds | updated |
| hekate | **6.5.5** (2026-11-11), supports firmware up to **23.5.0** | `hekate_ctcaer_6.5.5.bin` digest `09752abd…` |
| Nyx | **1.9.5** | updated through the `bootloader` files |
| `fusee.bin` | 1.12.2, re-issued 2026-11-13 (prefix `E8B8D926D5`) | downloaded and checked; **not placed on the card**, because this console boots through hekate |

### Tools used on the PC

| Tool | Version | Used for |
|---|---|---|
| Windows | 11 Pro (build 26200) | host PC |
| TegraRcmGUI | 2.6 (2019-07-02; unsigned installer, Defender scan clean) | injecting the hekate payload (this is what finally worked) |
| libusbK driver (from TegraRcmGUI) | bundled | USB driver for the Switch in RCM mode ("APX") |
| WinUSB driver (libwdi `apx.inf`) | Windows-native | what a web payload-injector page had installed; **did not work** for pushing the payload here |
| Zadig | 2.9 (validly signed by Akeo Consulting) | opened to inspect/replace the APX driver; no install through it was confirmed, and it was **not needed in the end** |
| hekate USB mode | built into hekate 6.5.5 | shows the SD card to the PC as a normal drive (D:, FAT32) |

---

## 3. What was tried that did NOT work, and why

| # | What happened | Why (and how sure we are) |
|---|---|---|
| 1 | Connected the Switch in its normal mode. Windows listed a "Nintendo Switch" USB device. At first this was **misread as the console's built-in media transfer** (screenshots only). | **Wrong first guess.** It was actually the **Haze** homebrew's MTP file server, and it did expose the SD card. We confirmed it by listing the SD card contents. (VERIFIED) |
| 2 | Over that Haze/MTP link, copying `daybreak.nro` and `reboot_to_payload.nro` worked, but **`package3` and `stratosphere.romfs` would not overwrite** (retried with a 25-second wait; hashes unchanged both times, no error shown). | **Cause UNKNOWN for the failed overwrite.** The owner explained the rule of this transfer mode: **files must be deleted before they can be replaced.** A scripted delete from the shell returned no result and no dialog (VERIFIED: file still present afterwards). Nothing was left half-written; the card stayed on the old, consistent Atmosphere 1.12.0. |
| 3 | Stray duplicate folders at the SD root: `atmosphere (1)`, `switch (1)`, `retroarch (1)`, and `hbmenu (1).nro`. | **REPORTED by the owner:** they were made by an earlier copy from Linux that copied the folder next to the original instead of merging into it. (VERIFIED: `switch (1)` and `hbmenu (1).nro` were exact copies; `atmosphere (1)` and `retroarch (1)` held extra files, so they were backed up before deletion.) |
| 4 | A web (WebUSB) payload injector page: the APX driver installed, but pushing the payload was very slow and **never completed**; reinstalling the driver reported "failed". | **VERIFIED:** the driver (WinUSB `apx.inf`) was installed and the last Windows setup log entry succeeded (exit 0); the Switch stayed in the APX state, which means the payload never started. **Cause of the stall: UNKNOWN.** The "failed" reinstall message appeared although the driver was already present. |
| 5 | A payload was pushed and "did nothing". | **VERIFIED:** from the PC side the device never left the APX state, so the payload had not run. Same transfer problem as row 4. |
| 6 | After the payload ran (see below), hekate showed **"old nyx gui found! there will be dragons. update bootloader folder!"** | **VERIFIED cause:** the `bootloader` folder on the SD card still had the old Nyx GUI, but the hekate payload was newer (6.5.5). They must match. |

### Why the old files were not simply overwritten blind
The scripted overwrite attempts (rows 2) left the card unchanged rather than half-written, which was lucky. Everything that was changed afterwards was backed up first and checked by hash.

---

## 4. What DID work, and why

1. **Backed up first.** Every file that would be replaced was copied off the card to the PC, then compared by hash to see exactly which Atmosphere release it came from (this is how "1.12.0" was proven instead of assumed).
2. **Hekate's USB mode.** With the Switch in hekate, the SD card appears on the PC as an ordinary FAT32 drive (D:). Normal file copies **overwrite directly**; there is no delete-first rule as with the MTP link. This is why the copy finally worked. (VERIFIED)
3. **Updated only what differs.** The release was extracted safely (no path tricks), every file compared to the card, and only changed files were copied. Skipped on purpose: `reboot_payload.bin` (the owner's own payload) and anything under `atmosphere/config/` or the owner's `hekate_ipl.ini`, `nyx.ini`, `patches.ini` and payloads.
4. **TegraRcmGUI 2.6 + its libusbK driver.** This pushed the hekate payload where the web injector had stalled. (VERIFIED: it launched; the owner confirmed it worked. **Why it worked where the web page did not: UNKNOWN**, the likely difference is the driver and the injection method, but that was not proven.)
5. **Updated hekate's `bootloader` files** (`nyx.bin`, `emummc.kipm`, `sc7exit_b01.bin`, `update.bin`) to 6.5.5 / Nyx 1.9.5, which removed the "old nyx" warning. (REPORTED by the owner: "that worked".)
6. **Verified by reading back.** After each copy the files were read back from the card and their hashes matched the official release.

---

## 5. Old vs new: what changed, and why it needed updating

| Release | Date | Relevant change (FROM RELEASE NOTES) |
|---|---|---|
| 1.12.0 | 2026-09-27 | Added firmware **23.0.0** support. Memory for custom sysmodules shrank; with browser-applet patches the budget was ~**16 MB**. |
| 1.12.1 | 2026-10-16 | Redesigned the browser-applet patches (the first design caused eShop/media crashes). **Custom sysmodule memory back to 40 MB.** Added support for new firmware-23.0.0 DNS and filesystem calls (`dns.mitm`, `fs.mitm`), fixing host redirection and custom themes that firmware 23 broke. Fixed PRODINFO backup on newer console models and some game compatibility. |
| 1.12.2 | 2026-11-11 | Basic support for firmware **23.5.0**; stability improvements. `fusee.bin` re-issued on 2026-11-13 to fix a no-game-card patch failure on 23.5.0. |

| hekate | Date | Change |
|---|---|---|
| 6.5.4 / Nyx 1.9.4 | 2026-09-28 | supports firmware up to 23.0.1 |
| 6.5.5 / Nyx 1.9.5 | 2026-11-11 | adds firmware **23.5.0** support (incl. emuMMC) |

**Why update (summary):** (a) the largest sysmodule memory budget returned in 1.12.1; (b) 1.12.2 and hekate 6.5.5 are the first versions that officially support firmware 23.5.0; (c) hekate's GUI files must match the hekate payload version.

---

## 6. The method that worked (step by step)

1. Download the Atmosphere zip and `fusee.bin` from the official releases page; confirm the SHA-256 against the value GitHub lists for each file.
2. Put the Switch in RCM, inject **hekate** with TegraRcmGUI, then in hekate choose **Tools → USB Tools → SD Card**. The card appears as a drive on the PC.
3. **Copy the existing files that will change to a backup folder on the PC.** Compare them to the release by hash.
4. Extract the zip into a staging folder. Copy over only the files that differ, with overwrite on. Leave `atmosphere/contents`, configs, saves, games, other homebrew and your own payloads alone.
5. From the hekate zip, copy the four changed `bootloader/` files (`sys/nyx.bin`, `sys/emummc.kipm`, `sys/l4t/sc7exit_b01.bin`, `update.bin`) the same way. Leave `hekate_ipl.ini`, `nyx.ini`, `patches.ini` and `payloads/` alone.
6. Read every written file back and check the hash. Eject the card in hekate, then launch your Atmosphere entry from hekate's **Launch** menu.

---

## 7. Troubleshooting seen along the way

- **Switch shows as "APX" in Device Manager** = it is in RCM mode and ready. If it shows an error, the right driver is not installed for that tool.
- **Payload never starts / the PC still shows "APX" afterwards** = the payload transfer did not complete. Try a USB port directly on the PC, another cable, or a different injector.
- **"old nyx gui found"** = update the files inside `bootloader/` (section 6, step 5).
- **A file will not overwrite over the Haze/MTP link** = delete it first, or use hekate's USB mode instead.

---

## 8. Open items (honest list)

- **UNTESTED:** *Breath of the Wild* with the owner's extra features on Atmosphere 1.12.2. This is the real success test for the memory problem.
- **UNKNOWN:** the console's firmware (HOS) version.
- **UNVERIFIED:** the Atmosphere version shown on the console after the final boot. Check it in the console's System Settings → System (or hbmenu) and write it here.
- **UNKNOWN:** the exact previous Nyx version.
- **UNVERIFIED:** `atmosphere/reboot_payload.bin` and the old `bootloader/update.bin` were identical 135,120-byte files, and the text "6.5.5" appears inside it. Its exact origin is not proven, and the setting `updater2p=1` in hekate's config is believed (not confirmed) to refresh it from the new `update.bin` the next time hekate starts.
- **UNTESTED:** other consoles and firmware versions; this record covers one unpatched Switch V1.

---

## 9. Follow-up (added later on 2026-12-10): did the update fix the memory problem?

**REPORTED by the owner:** after the update, the memory readout in UltraCam's overlay (`Memory 3185.2/3189.0 MB`, `Reserve 31.6/32.0 MB`) is the same as before. **The update alone did not change it.**

**Test done and undone:** three optional background modules (a clock tool, a fan controller and an overlay loader) were switched off, not deleted, after a backup, and the owner played again. **No change in the readout**, so those modules are not what it measures. They were switched back on at the owner's request, and their boot settings were checked against the backup.

**What UltraCam's own log showed (VERIFIED, read from the card in hekate USB mode):**
- UltraCam Wilds EA 22.0, built Nov 23 2026, on Breath of the Wild **1.9.0** (the game's latest version, released 2026-02-17; the owner reports UltraCam has worked on it for 5-6 months).
- At launch it logs `process used=3185 MB total=3189 MB`. This is the game's own memory pool as UltraCam sees it at launch, not memory being used up by features.
- UltraCam reserves its own 32 MB heap (`ReserveHeap 32 MB`), and the overlay shows it nearly full.
- **57 patches listed, 11 unresolved** in the last two sessions: ProjectionSwitch, Ragdoll, TripleBuffer0 to 3, Magnesis, Music, StaminaRegen, StaminaBow, FlurryRush.

**Interpretation (UNVERIFIED):** the "extra features that will not load" may be those unresolved patches, not a memory shortage. Atmosphere's 16 MB / 40 MB figure applies to custom system modules, which Atmosphere's notes say are carved out of a different pool from the game's, so it is not expected to change the game's number. A question was drafted for UltraCam's author about what `Memory` and `Reserve` count and whether the 11 patches are expected on 1.9.0. **No answer yet.**

**Honest status:** the update itself (Atmosphere 1.12.2, hekate 6.5.5) is done and verified. The memory limitation is **not fixed and its cause is not proven.**

---

*This guide was brought to you by **Future @I LLC** — [futureati.app](https://futureati.app).*
