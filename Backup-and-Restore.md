# Backup and Restore

The **Continuity Engine** lets you save named snapshots of your plugin
settings and restore them later. Backups survive plugin uninstall and
reinstall, so you can pick up where you left off after an update, a
fresh install, or an experiment that did not work out.

Settings are accessed via: Settings > Plugins > PeppyMeter Screensaver >
Settings > **Backup and Restore**

## What Gets Backed Up

Each backup is a named snapshot containing three files:

| File                    | What it holds                                               |
| ----------------------- | ----------------------------------------------------------- |
| `config.json`           | All plugin UI settings (alsa, timeout, meter, remote, etc) |
| `peppymeter_config.txt` | PeppyMeter engine config (active folder, meter, cache)     |
| `spectrum_config.txt`   | PeppySpectrum engine config (active folder, spectrum)      |

Plus a small `manifest.json` describing the backup (schema version,
plugin version, creation timestamp, name).

**Not backed up:** meter template folders, skin assets, fonts. Those
live under `/data/INTERNAL/peppy_screensaver/templates` and
`/data/INTERNAL/peppy_screensaver/spectrum-templates` and are controlled
by the separate **Do Not Delete Themes** setting.

## Where Backups Are Stored

All backups live under:

```
/data/INTERNAL/peppy_screensaver/backups/<name>/
```

This location is inside the plugin's Internal Storage data directory,
which is preserved across uninstall and reinstall. That is what makes
restore-after-reinstall work: the backup directory is not touched by
plugin removal.

Each backup is a directory named after the backup name, containing the
three config files and a manifest.

## Creating a Backup

1. Open the **Backup and Restore** section in plugin settings.
2. Type a short descriptive name in the **Backup name** field.
3. Click **Create backup**.

### Naming Rules

- Letters, digits, spaces, dots, hyphens and underscores only.
- Max 64 characters.
- No path separators (`/`, `\`), no `..`, no quotes.

If the name fails validation you get a toast with the reason.

### Collision Policy

If a backup with the same name already exists the create request is
rejected with a toast asking you to delete the existing one first or
pick a different name. **Existing backups are never silently
overwritten.**

### Disk Space

If Internal Storage has less than 10 MB free, the create request is
rejected with a toast. Backups themselves are tiny (typically well
under 100 KB) but the 10 MB floor protects you from running Internal
Storage dry.

### Quantity Warning

There is no hard cap on the number of backups, but once you reach 20 or
more you get a non-blocking warning toast suggesting you delete old
ones. Ignore it and keep creating if you want; the warning is just
advice to keep the list manageable.

## Restoring a Backup

1. Open the **Backup and Restore** section.
2. Pick an entry from the **Existing backups** dropdown. The newest
   backup is at the top. Each entry shows the name, creation date, and
   the plugin version that created it.
3. Click **Restore selected backup**.

The restore process:

1. Validates the backup manifest and schema version.
2. Parses all three backup files to catch corruption before touching
   any live file. A corrupt backup is rejected with a toast and **no
   changes are made** to your current live config.
3. Copies the three files into place.
4. Reloads all in-memory caches so the plugin sees the restored values
   immediately.
5. Re-applies derived state from the restored config: alsa pipeline,
   display port, Spotify or Soloist metering, Airplay redirect, SMB template
   permissions, and the Do Not Delete Themes `.preserve` flag.
6. Bumps the config version hash so remote clients pick up the new
   config on their next sync.
7. Removes the meter run flag so PeppyMeter restarts with the new
   settings on the next trigger.

You should see a "Backup restored" toast when it completes. The meter
itself will restart on its next playback or idle trigger.

### Cross-Version Restore

A backup can be restored by the same plugin version that created it,
or by any newer plugin version that understands the same schema version
(currently schema version 1). A backup created by a future plugin
version with a newer schema will be rejected with a toast asking you to
update the plugin first.

## Deleting a Backup

1. Pick the backup from the **Existing backups** dropdown.
2. Click **Delete selected backup**.

Deletion is permanent. The backup directory and all its files are
removed.

## Typical Use Cases

- **Before a plugin update.** Create a backup called `pre-update`
  before you install a new plugin version. If anything goes wrong you
  can restore to exactly the state you had.
- **Before an experiment.** Trying a new skin, new spectrum template,
  or new performance settings? Backup first, experiment, restore if it
  does not work.
- **Multiple setups.** Keep backups for different listening scenarios:
  `studio`, `bedroom`, `headless-server`, `gelo5-dark-vinyl`. Switch
  between them by restoring the relevant backup.
- **Moving to a fresh install.** If you need to reinstall Volumio or
  the plugin from scratch, your backups remain in Internal Storage and
  can be restored after the fresh install.

## Troubleshooting

**"A backup with this name already exists"** - delete the existing one
first or pick a different name. The plugin will never silently
overwrite a backup.

**"Not enough free space in Internal Storage"** - clean up space in
`/data/INTERNAL` before creating a new backup. Check
`/data/INTERNAL/peppy_screensaver/templates` and
`/data/INTERNAL/peppy_screensaver/spectrum-templates` for unused
templates.

**"Backup manifest is missing or invalid"** - the backup directory is
damaged. The manifest.json file is missing, corrupted, or has an
unknown schema. Delete this backup; it cannot be restored.

**"This backup was created by a newer version of the plugin"** - the
manifest schema version is higher than the current plugin supports.
Update the plugin to a newer version that understands this schema.

**"Backup files are missing"** - one or more of the three config files
inside the backup directory has been removed. The backup cannot be
restored; delete it.

**"Backup config.json/peppymeter config.txt/spectrum config.txt is
corrupted"** - the named file inside the backup failed to parse. The
backup is damaged; delete it. Your live config is untouched because the
restore aborts before writing anything.

**Restored settings did not take effect** - the meter restarts on its
next trigger, not instantly. Start playback or wait for the idle
timeout to see the restored visuals.

## Manual Access

If you need to work with backups outside the UI (for example, to copy
them to another device or take them off the Pi), they live at:

```
/data/INTERNAL/peppy_screensaver/backups/
```

You can browse this directory over SMB if the **Allow template updates
via network share** setting is enabled, or via SSH.

Copying a backup directory from one Pi to another is supported: drop
the named directory into `/data/INTERNAL/peppy_screensaver/backups/` on
the target Pi and it will appear in the dropdown next time you open
plugin settings. Plugin version compatibility rules still apply.

## See Also

- [[Plugin-Settings]] - All plugin settings
- [[Installation]] - Fresh install and update procedures
- [[Troubleshooting]] - General troubleshooting
