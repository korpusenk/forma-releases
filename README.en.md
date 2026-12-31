<p align="center"><img src="media/forma.png" width="72" alt=""></p>
<h1 align="center">Forma for Warframe</h1>
<p align="center">Compare relic rewards, value your inventory and spot the last part of a set.</p>
<p align="center">
  <strong><a href="https://github.com/korpusenk/forma-releases/releases/latest/download/Forma-Setup.exe">Download for Windows x64</a></strong> ·
  <a href="https://github.com/korpusenk/forma-releases/releases/latest">Release notes</a> ·
  <a href="README.md">Русский</a>
</p>

![Four rewards with platinum prices, Ducats, owned copies and set progress](media/rewards.png)

Here **reward 3 has the highest price**, while **reward 1 completes a set**. Gold highlights the highest platinum value. Stars mark items on your wishlist. You choose the reward in Warframe.

## Get started

1. Download [**Forma-Setup.exe**](https://github.com/korpusenk/forma-releases/releases/latest/download/Forma-Setup.exe). The installer can create a desktop shortcut and start Forma with Warframe.
2. Run Warframe in windowed or borderless mode. The **app interface is in Russian**. Choose **RU** or **EN** in settings to match the game text.
3. Open **Inventory → Prime Parts** in Warframe. Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd>, scroll when prompted and use the same shortcut to finish. Review yellow rows before saving.
4. To scan mods, use the Orbiter's **Mods station**. Keep the pointer off the cards and scroll right, leaving one full column from the previous view. Separate stacks of the same mod and rank on one screen count together. Repeated frames do not increase the total.

<details>
<summary><strong>Optional automatic scrolling</strong></summary>

Manual scrolling is the default. The [Warframe EULA](https://www.warframe.com/en/EULA) restricts automated control. Using automatic scrolling may put your account at risk.

1. In Forma, open **Сканировать**, check **Автопрокрутка при сканировании**, then select **Начать с прокруткой**. Forma remembers your choice on this PC.
2. For Prime parts, relics and arcanes, leave the pointer between columns. At the Mods station, leave it between rows or just above the bottom scroll bar. Release the keyboard and mouse buttons.
3. Forma returns to the start, then advances one step after reading each stable view. Switching windows, skipping a page or a stalled list stops automatic scrolling. If Warframe ignores the wheel, you can continue manually.
4. When **Готово** appears, review the result. Press **Ctrl + Alt + S** to start or stop subsequent scans. To return to manual mode, uncheck the option and select **Начать**.

</details>

> **Requirements** include Windows x64, [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) and Windows OCR for the selected game language. The installer has no Windows Authenticode signature. Downloads work without a GitHub account.

## In-game overlays

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>E</kbd> | Compare relic refinement options before a mission or between rounds |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd> | Compare four rewards and highlight the most valuable recognized item |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Start or finish scanning |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F</kbd> | Toggle compact view |

![Expected value and Void Trace cost for four Axi S6 refinement levels](media/refine.png)

Forma weights each reward's price by its drop chance and compares the expected gain with the cost in Void Traces. The figure is an average over many openings. Individual drops vary.

If the overlay misses a selection, highlight the relic, wait for the possible rewards to appear and press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>E</kbd>. Check the starting grade if the panel assumes Intact. **≈** indicates a WFInfo average. The overlay switches to [Warframe Market](https://warframe.market/) seller prices when fresh quotes are available for the recognized parts.

## Inventory and trading

![Forma catalog with bilingual search, buy and sell prices and Ducats](media/catalog.png)

| Tab | What it does |
| --- | --- |
| **Инвентарь** · Inventory | Check platinum and Ducat totals, track mod and Arcane ranks, export CSV. |
| **Каталог** · Catalog | Search in either language, open the wiki and copy a whisper for an in-game seller. |
| **Хочу** · Wishlist | Track desired items, find drop locations and set price alerts. |
| **Комплекты** · Sets | Find missing parts and compare selling a set with selling individual parts. |
| **Продажа** · Sales | Connect your Market account to list an item, remove an order or record a completed sale. |
| **Тренды** · Trends | Review price movements, inventory history and recorded trades. |

<details>
<summary><strong>Rescanning and backups</strong></summary>

A regular scan updates only selected rows. Use full replacement only after scanning the whole category with filters cleared. Review changes to zero first. A missed card can look like an item you used up.

Inventory, preferences and backups stay on your PC. Open **Настройки → Обновления и резервные копии** to make a backup. Scanning and public price checks work without a Market login.

</details>

<details>
<summary><strong>Updates</strong></summary>

Installed copies check [GitHub Releases](https://github.com/korpusenk/forma-releases/releases) on startup and every six hours. After a network failure Forma retries in 5 minutes, then in 15 minutes and then hourly. It verifies the signed release manifest, version, file size and checksum. Updates take effect on the next launch. Use **Настройки → Обновления и резервные копии** to check manually or turn automatic updates off.

For version 1.0.2 or earlier, install the latest **Forma-Setup.exe** once. Leave Forma.exe and forma-update.json to the updater. This repository hosts documentation, images and packaged releases.

</details>

---

<sub>Forma is an unofficial companion, independent of Digital Extremes and Warframe Market. Screenshots use a test profile. Prices change.</sub>
