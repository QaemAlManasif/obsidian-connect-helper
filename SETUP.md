# Set up Obsidian Connect with the Obsidian Connect Helper

> The latest version of this guide is at **[qaemdev.com/guides/obsidian-connect-setup](https://qaemdev.com/guides/obsidian-connect-setup)**.

Obsidian Connect puts your Obsidian vault on the XENEON EDGE: today's note with its tasks, what's due, your bookmarks, recent notes, tags and the days you wrote. It reads your vault straight from its folder on your PC through the Obsidian Connect Helper, a free app for your PC. There's no sign-in, no Obsidian plugin and no key to paste.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.45 or newer, on Windows.**
> - **The Obsidian Connect Helper**, QaemDev's free helper app. Step 1 installs it.
> - **Obsidian**, with a vault you've opened at least once on this PC.

## Step 1: Install the Obsidian Connect Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Obsidian Connect Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/obsidian-connect-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper reads your vaults and makes the changes you ask for. It starts with Windows and runs in the background, with no window and no tray icon: open **Obsidian Connect Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Obsidian Connect before, your settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\obsidian`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought it on qaemdev.com, download it from [Account → Downloads](https://qaemdev.com/account/downloads). The [Obsidian Connect page](https://qaemdev.com/products/obsidian-connect) links to both.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Open your EDGE's layout in iCUE and drag **Obsidian Connect** onto it. It fits every tile size, horizontal or vertical, and long lists scroll inside the tile.

In the widget's settings beside the layout, choose a **Widget type** and a **Design**:

| Widget type | What it shows |
| --- | --- |
| Today | Today's daily note, with its tasks to tick and how many are done. |
| Tasks | Open tasks from the whole vault, a folder, a tag or one note, with due dates and priorities. |
| Pinned | Your Obsidian bookmarks. |
| Recent notes | The notes you edited or made last. |
| Quick capture | A bar to add a task or a line, plus quick lines one tap away. |
| Note preview | One note, rendered, scrolling inside the tile. |
| Stats | Notes, words, your writing streak and open tasks, with a year's calendar of the days you wrote. |
| Tags | Your tags and how many notes carry each. |

The four designs are **Paper**, **Cards**, **Focus** and **Strip**. Add the widget more than once to give each copy its own job.

## Step 4: Pick your vault

There's nothing to sign in to. Obsidian Connect lists the vaults Obsidian knows on this PC.

1. Tap the gear on the widget and open the **Vault** tab.
2. Switch on the vaults Obsidian Connect may read. If the widget shows **Use "…" here?**, tapping **Use it** does the same for that vault.
3. Under **This copy shows**, pick the vault for this copy, or leave it on **The first vault switched on**.

**A vault that isn't listed.** Type its folder, such as `C:\Users\you\Notes`, under **Add a folder** and tap **Add**. The folder has to be an Obsidian vault: open it in Obsidian once first. **Look again** refreshes the list.

## Step 5: Allow the widget

The first time the widget connects, a small window from the Obsidian Connect Helper asks whether **Obsidian Connect** may use your notes, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: copies of the same widget share the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Obsidian Connect Helper on your own PC.

## Daily notes

Obsidian Connect follows your vault's own daily note settings: the same folder, date format and template Obsidian uses. It reads them from Obsidian's **Daily notes** core plugin, or from **Periodic Notes** when that plugin has daily notes switched on. With neither set, notes are named `YYYY-MM-DD` in the vault's top folder.

When today's note isn't there yet, the Today view says so and offers **Start it**. The widget makes the note from your daily note template, filling in `{{date}}`, `{{time}}` and `{{title}}` as Obsidian's Templates plugin does.

In the widget's **Show** settings for Today, choose whether completed tasks show and how the date reads.

## Tasks and due dates

Tasks are ordinary Markdown tasks (`- [ ] …`). The widget reads dates and priorities the way the **Tasks** plugin writes them, so you don't need the plugin installed to see them:

- **Due date:** `📅 2026-10-14`, or Dataview's `[due:: 2026-10-14]`.
- **Scheduled and done dates:** `⏳` and `✅`.
- **Priority:** `🔺` highest, `⏫` high, `🔼` medium, `🔽` low, `⏬` lowest.

In the **Show** settings for Tasks, choose where tasks come from, which ones show (overdue, today and overdue, the next 7 days, with or without a date), a minimum priority, the order, and how Paper and Focus group them.

**Done dates** in the **Taps** settings adds `✅` and today's date when you tick a task, as the Tasks plugin does. It's off by default.

## Working in the tile

- **Tick a task** by tapping its box.
- **Hold a row** for its menu: edit the line, change a task's due date, or delete the line. Deleting asks for a second tap.
- **Hold the title** for the widget's menu: browse the vault's folders, search note names and words, open today's note, add a task or line to any note, make a new note from a template, or switch vault when you have more than one.
- **Open notes** in the widget, with their tasks to tick and `[[links]]` to follow, or straight in Obsidian. Choose under **Notes open** in the **Taps** settings.

## What it can access

The Obsidian Connect Helper reads the vaults you switch on, from their folders on your PC. It changes a note only when you tick, add, edit or delete something, and then it changes only that one line. If the note changed since the widget read it, nothing is written. Line endings and the file's encoding are kept.

Your notes never leave your PC. The widget talks only to the helper on `127.0.0.1`, and only widgets you allow can use your notes. Opening a note in Obsidian uses Obsidian's own `obsidian://` links.

## Good to know

- **Settings in two places.** Widget type, design, rows, spacing, text size and colours are also in iCUE's widget settings, and the two stay in step. The vault, folders, tags, capture and taps are only in the widget's own settings.
- **Quick capture** adds to today's note or to an inbox note you name (made if it isn't there), under a heading you choose, as a task, a bullet or plain text.
- **Obsidian doesn't need to be open.** Notes show without it; opening one in Obsidian needs Obsidian installed.

## Troubleshooting

### "Qaem Hub isn't running"

The Obsidian Connect Helper isn't running. Open **Obsidian Connect Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Turn on Obsidian Connect in Qaem Hub"

The widget can't find the Obsidian Connect Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Not allowed"

The helper was told no, or nobody answered in time. If nobody answered, tap **Ask again** and click **Allow** in the helper's window. If it was denied, open **Obsidian Connect Helper** from the Start menu and reset the allowed widgets, so the widget asks again.

### "Open a vault in Obsidian once, or add a notes folder"

No vaults were found. Open your vault in Obsidian once on this PC, then tap **Set up** and **Look again**. Or add the vault's folder by its path in the **Vault** tab.

### "That folder isn't an Obsidian vault"

Folders added by path must be Obsidian vaults. Open the folder in Obsidian once (**Open folder as vault**), then add it again.

### "… moved or was deleted"

The vault's folder isn't where it was. Tap **Pick a vault** and choose it again, or add its new location.

### A tick or a new line didn't stick

If the note changed since the widget last read it, the widget writes nothing, so it never overwrites your edit. Wait a moment for it to catch up, then try again. **Read the vault again** in the title menu reads everything afresh.

### Today's note isn't the one Obsidian opens

Check the vault's **Daily notes** settings in Obsidian (or Periodic Notes, if you use it). The widget uses the same folder and date format.
