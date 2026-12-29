<p align="center">
  <img src="media/1.1.0.0/logo.png" width="152" height="152" alt="A red tractor on an open ledger with crop rows and a rising gold arrow">
</p>

<h1 align="center">Field Profitability Ledger</h1>

<p align="center">
  <strong>Farming Simulator 25 · Version 1.1.0.0 · Single-player only on PC and Mac</strong>
</p>

<p align="center">
  <a href="https://github.com/user01010111/FS25_FieldProfitabilityLedger/releases/download/v1.1.0.0/FS25_FieldProfitabilityLedger.zip"><strong>Download mod (.zip)</strong></a> ·
  <a href="https://github.com/user01010111/FS25_FieldProfitabilityLedger/releases/download/v1.1.0.0/FieldProfitabilityLedger.html"><strong>Download offline companion (.html)</strong></a> ·
  <a href="https://github.com/user01010111/FS25_FieldProfitabilityLedger/releases/tag/v1.1.0.0">Release notes</a> ·
  <a href="https://github.com/user01010111/FS25_FieldProfitabilityLedger/issues">Report an issue</a>
</p>

Which field had the higher margin per hectare, and why? Field Profitability Ledger records field work, inputs, machinery use, labour and harvests by crop cycle. Open the **Farm** tab to see how yield, selling price and costs affect your estimated margin.

![The Differences screen compares cotton on fields 42 and 31 and breaks down the effect of output, price and costs per hectare.](media/1.1.0.0/field-comparison.png)

*The recorded cotton prices are almost identical. Field 42 produced more per hectare than field 31, enough to outweigh its higher costs.*

## Get started

1. **Back up your save.** Download [FS25_FieldProfitabilityLedger.zip](https://github.com/user01010111/FS25_FieldProfitabilityLedger/releases/download/v1.1.0.0/FS25_FieldProfitabilityLedger.zip) and place it in your Farming Simulator 25 `mods` folder. Do not unpack or rename it.
2. Enable **Field Profitability Ledger** when loading a single-player save. Press <kbd>Left Alt</kbd> + <kbd>L</kbd> to open it. You can rebind the shortcut in the game controls.
3. Select a field in **Fields**. **Overview** shows the estimated crop value, included costs, margin and break-even price per 1,000 L. Open **Activity** to check the records behind the totals.
4. Once harvesting is finished, stop any helpers and choose **Overview → Close completed cycle** before starting the next crop. Completed cycles supply the history for comparisons and planning.

**Version 1.1.0.0 targets FS25 1.26.** Multiplayer and dedicated servers are unsupported. You can also install through [ModHub](https://www.farming-simulator.com/mod.php?mod_id=369866). Check the listed version first, as availability can differ between ModHub and GitHub.

## Explore your farm

| Farm summary | Machine sessions |
| --- | --- |
| [![Farm summary with open costs, completed margins and the number of contributing cycles](media/1.1.0.0/farm-summary.png)](media/1.1.0.0/farm-summary.png) | [![Sessions grouped by operation and machine, with time and flagged record counts](media/1.1.0.0/sessions.png)](media/1.1.0.0/sessions.png) |
| See what you’ve spent on open cycles and how completed crops performed. Check how many cycles contributed to each figure. | Find a machine by name, then inspect its work sessions and any records with incomplete evidence. |

| Crop planning | Selling prices |
| --- | --- |
| [![Plan showing projected harvest, costs and how many cycles support each estimate](media/1.1.0.0/crop-plan.png)](media/1.1.0.0/crop-plan.png) | [![Connections showing buyer quotes, the Workplan crop and Precision Farming score](media/1.1.0.0/selling-prices.png)](media/1.1.0.0/selling-prices.png) |
| Use your harvest history to estimate inputs for a proposed area. Add several fields to a shopping list. | Try a buyer’s quote with **Use price**. Workplan adds the planned crop and Precision Farming adds the parcel score. Both mods are optional. |

Margins are estimates. An open cycle can still collect costs, and missing records can affect the result. Check **Farm → Evidence** before comparing fields. Use **Farm → What if?** to try a price, labour rate or extra pass without changing the original records.

## Offline companion

[Download FieldProfitabilityLedger.html](https://github.com/user01010111/FS25_FieldProfitabilityLedger/releases/download/v1.1.0.0/FieldProfitabilityLedger.html) and open it in a desktop browser. **Keep the HTML file outside the mods folder.** It runs locally without a server or account. Two sample farms let you explore the reports before your first export.

![Offline companion showing the sample farm Kōwhai Downs, with a margin chart and a breakdown of spending](media/1.1.0.0/companion.png)

### Open your own farm

1. In the game, choose **Farm → Exports → Export all**. Stay on that page until **Export complete** appears.
2. In your Farming Simulator 25 user folder, open `modSettings/FS25_FieldProfitabilityLedger/exports/`. Choose your save slot and the numbered snapshot folder shown in the game. For example, the first export from slot 3 is in `savegame3/snapshot-000001/`.
3. In the companion, choose **Open exports** or drag in one of the files below. The first import replaces the samples. Pick your farm under **Snapshot and farm**.

| File | What you can explore |
| --- | --- |
| **`snapshot.json`** | The full report, including recorded inputs, fuel and working time where available. Start here for the Planner. |
| **`performance.csv`** | One row per crop cycle with costs, projections and evidence flags. The companion also accepts `FieldProfitabilityLedger_performance.csv` from **Settings → Export field performance (CSV)**. |

Use **Field history** to follow a rotation, **Compare** to test two harvests at the same price, or **Planner** to estimate the extra yield needed to cover another pass. Choose **Save CSV** to export the current report or **Print** to print or save a PDF.

The companion processes your files locally. Closing or reloading the tab clears the imports. Keep the original exports to reopen them later, and keep savegame backups for recovery.

## Support

[Report a bug or request a feature](https://github.com/user01010111/FS25_FieldProfitabilityLedger/issues). Include your mod and game versions, map, platform and steps to reproduce the problem. Remove personal information from logs and check exports for field aliases and other farm details before sharing.

[Licence](LICENSE)
