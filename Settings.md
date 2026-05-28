Choose "Settings" from the Options menu to open the settings dialog. The Settings is divided into 5 pages.

View settings

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/d9ea97c1-90d6-4fe5-87f8-8f1854354690" />

### Font

Choose a font for the log file display.

### Follow tail enabled

Configures if the Follow tail option is enabled by default.

### Filter tail enabled

Configures if the Filter tail option is enabled by default. See [Filter](https://github.com/LogExperts/LogExpert/wiki/Basic-filter-functions) for details.

### Sync filter list enabled

Configures if Sync filter is enabled by default. See [Filter](https://github.com/LogExperts/LogExpert/wiki/Basic-filter-functions) for details.

### Show column finder

Displays a small drop down where shown columns can be selected. Selecting one of the columns focuses the GUI to that column.

<img width="394" height="92" alt="image" src="https://github.com/user-attachments/assets/92504efe-098e-4a62-a730-dab80003cca7" />

### Dark Mode (Experimental)

Activates the dark mode, this is only available from the version with .net 10 on wards

Requires a restart to take effect!

### Language

Choose one of the following languages:
* English
* German
* Chinese (in newer version, some of the translations might not be accurate or wrong)

Requires a restart to take effect!

### Default Encoding

Specify a default encoding for the files
* us-ascii
* Default .net (normally utf-8)
* iso-8859-1
* UTF-8
* Unicode (UTF-16)
* windows-1252

### Maximum filter entries

Maximum saved filter entries

### Maximum filter entries display

The maximum filter entries that are displayed in the drop down

### Maximum line length

Defines the maximum line length that is display in the user interface, default is 20.000 characters, depending on the use case this can have an impact on performance.

Requires a restart to take effect!

### Maximum Display length

Defines the maximum amount of characters display per line (this can differ from the actual line length)

Requires a restart to take effect!

### Ask before closing tabs

If checked, you will see a "really close?" dialog when closing a tab.

### Allow only 1 instance

If checked, only one instance of LogExpert can be started. Additional instances will quit immediately. All files (given by command line args) will be loaded by the one and only running instance.

**_Show Error Message_**
If checked, shows an error message when only 1 instance is allowed, that a second one cannot be opened

### Re-open last used files

If checked, LogExpert will load the last used files on startup.

### Show tail state on tabs

Shows an additional LED on every file tab. The LED shows the current state of Follow tail on every tab. See [File handling](https://github.com/LogExperts/LogExpert/wiki/File-handling) for more information. The Color button lets you choose a color for the LED.

### Set last column width

You can force a column width for the rightmost column. Just enable the option and adjust a value of your choice. The column with is applied every time a Columnizer is selected (i.e. loading a file or changing the Columnizer).

If you don't use this option, the width of the last column is determined automatically by using the width of the displayed lines when selecting a Columnizer.

## Timestamp features
<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/96981d97-662f-43db-b205-950bd0f498e8"/>

Choose here if you want to see the timestamp control in the status line. You can also choose how you want the control to operate: by left/right dragging or by up/down dragging. See [Timeshift](https://github.com/LogExperts/LogExpert/wiki/Timeshift) for more information.

The options for the Time spread display are described in the [Time spread view help page](https://github.com/LogExperts/LogExpert/wiki/Time-spread-view).

## External tools

The settings for the external tools are described in the [External tools](https://github.com/LogExperts/LogExpert/wiki/External-tools) section of this document.

## Columnizers

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/1b4fc9fd-c54d-4cea-8c54-cea1948a3819" />

You can set default [columnizers](https://github.com/LogExperts/LogExpert/wiki/Columnizers) for file names matching a file name mask.

Each row in the table defines:

| Column | Purpose |
|---|---|
| ⚠ (icon) | Shown when the chosen columnizer is no longer installed. Such rows are skipped at load time. |
| **Mask** | The pattern that the file name (without path) is matched against. |
| **Type** | `Glob` (default) — uses `*` and `?` wildcards. `Regex` — uses .NET regular expression syntax. |
| **Columnizer** | The columnizer applied when the mask matches. |

To add a row, type a mask into the empty last row and pick a columnizer.
To remove a row, select it and click **Delete**.

### Columnizer selection priority

LogExpert has up to four sources of "which columnizer should this file open with?": 
1. the per-file **persistence file** (`.lxp`), 
2. the **columnizer history** (last 40 files), 
3. the **mask list** on this tab,
4. and **AutoPick** (content-based detection). 
The radio group on this tab controls the order in which they are consulted:

- **Use history then mask** *(default)* — persistence → history → mask  → AutoPick → built-in default. Each file remembers the columnizer you last chose for it; the mask list is the fallback for files you have not opened before.
- **Use mask, then history** — persistence → mask → history → AutoPick
  → built-in default. The mask list outranks history but a per-file
  `.lxp` still wins.
- **Use mask, override per-file persistence** — mask → persistence →
  history → AutoPick → default. The mask list is treated as policy:
  when a mask matches, its columnizer is applied even if the file has
  an `.lxp` that remembers a different columnizer. Only the columnizer
  field of the `.lxp` is overridden — bookmarks, filters, highlight
  groups, and other per-file state still restore as normal.

### Automatically pick for new files

When checked, LogExpert will run content-based detection to choose a columnizer for files that none of the sources above produced a hit for. It does
**not** override an explicit mask, history, or persistence hit; it fills the gap when nothing else matches.

## Highlight

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/aa78dfff-487d-498e-82a0-890dee07b09c" />

You can select default [Highlight](https://github.com/LogExperts/LogExpert/wiki/Highlighting) groups for file names matching a file name mask. 

For adding new entries enter a file name mask into the empty field at the last line and choose a columnizer from the list. To delete an entry select it and click on the Delete button.

## Control Characters
<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/1ce04bb4-e837-4e98-9872-1e2aebdcc21d" />

Within this settings tab the display of different control characters can be activated. Foreground and background color can be choosen as well as the way the control characters are copied into the clipboard.

Following display style is possible:
* Unicode control pictures
* Caret notation
* C escape sequence
* Abbreviation
* ISO 2047 graphics

Examples:
Deactivated:

<img width="850" height="211" alt="Image" src="https://github.com/user-attachments/assets/cc09c6f9-8afa-4690-8a13-6756eeaf5026" />

Activated with Color:
Unicode:

<img width="799" height="260" alt="Image" src="https://github.com/user-attachments/assets/fe4bd2e5-013a-488a-aa72-ded797917e13" />

Caret Notation:

<img width="865" height="267" alt="Image" src="https://github.com/user-attachments/assets/722ce863-dcc2-448d-aa9b-efceb655d77a" />

C escape sequence:

<img width="934" height="246" alt="Image" src="https://github.com/user-attachments/assets/fee78877-5a70-47b5-b386-0f97039aaeae" />

Abbreviation:

<img width="1003" height="259" alt="Image" src="https://github.com/user-attachments/assets/b0e52ea3-d775-4add-9e9e-54bb6fa8ba80" />

ISO 2047 graphics:

<img width="847" height="227" alt="Image" src="https://github.com/user-attachments/assets/0b532f6d-4d0b-47c7-8843-87241f9a3f69" />

Copied displayed form and raw (raw is shown because notepad++ display has been activated, otherwise it would not be displayed!)

<img width="1424" height="81" alt="Image" src="https://github.com/user-attachments/assets/c672233a-aac1-49e1-a44c-e844a0ed9ccd" />

## Multi File

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/445650d0-fc5f-4595-9816-38c60985759b" />

This page configures how LogExpert operates if you load multiple files at once. Multiple files can be loaded by selecting more than one file in the Open file dialog or by drag & drop multiple files onto LogExpert.

The default behaviour is to load every file into a separate tab window. But you can also configure that LogExpert treats the files as [MultiFile](https://github.com/LogExperts/LogExpert/wiki/MultiFile). So you can use the MultiFile feature even if your file names don't fit the naming convention for the automatic MultiFile feature. Note that LogExpert cannot handle a logfile rollover with MultiFiles correctly, if the logfiles don't follow the naming convention.

## Plugins

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/bdd9ef1a-2cd7-47f4-8150-f6b5f113db16" />

Here you can configure the plugins, if you have any plugins available. The config options depends on the plugin. If the plugins provides an in-place config dialog you will see the settings directly embedded on the Plugins tab (like in the screenshot above). If the plugin needs a larger GUI, it can provide it's own config dialog. In this case you will see a "Config" button which causes the plugin to show its own dialog.

## Persistence

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/57d5ddfe-7251-4643-9b80-49b102d40f50" />

Here you can choose if LogExpert saved [persistence](https://github.com/LogExperts/LogExpert/wiki/Persistence) files automatically. A persistence file is an XML files which contains informations about a logfile. You can also select an location where to store these files.

A persistence files has the file extension .lxp. If you Choose "Same directory as log file" the persistence file will have the same name as your log file (with added .lxp). If you choose one of the other options, the persistence file name is built from the absolute pathname of your log file (with added .lxp).

### Portable Mode

If checked, all data is saved in the folder of the executable, for more information read [Portable Mode Wiki Page](https://github.com/LogExperts/LogExpert/wiki/Portable-Mode)

Memory / CPU

<img width="958" height="595" alt="image" src="https://github.com/user-attachments/assets/ba3513d4-9ccc-4d38-b16a-3c0b1228c431" />

You can adjust the memory that uses LogExpert for buffering lines. Also you can adjust the file polling interval for the tail mode.

## Buffer usage

The buffer usage for every file can be adjusted. When working with large files you should consider to increase the defaults. This will speed up operations like filtering a lot! This is especially true when opening log files directly from a network drive (which is not recommended for large files).

Here's how it works internally:

When loading files, LogExpert will group all lines into blocks. The number of lines per block can be adjusted. When the maximum number of blocks is reached, LogExpert will start to remove blocks from memory. The blocks which are used least will be removed at first. As soon as one of the lines of a removed blocks is needed again (because of scrolling or searching/filtering) the complete block will be reloaded from the file.

To find optimal sizes you can experiment a bit. For my system it seems be be a good choice to have large blocks (about 500 to 3000 lines) instead of too much blocks. But this experience may vary from system to system.

For a better performance the buffer limit will not be checked every time a block is added. Instead there's a kind of garbage collector thread which checks the number of blocks from time to time (10 secs interval for now). This means there may be a larger memory consumption for some seconds, before blocks are free'd by the garbage thread.

Buffer usage values count for every loaded file. If you have 10 large files open with settings of 2000 lines/block and number of blocks = 100, you will have 2.000.000 lines in memory. Beause the internal representation of strings is 2-byte-Unicode, every character will take 2 bytes of memory. That means, a 40 MB ASCII log file will consume about 80 MB memory if loaded completely.

If you're using LogExpert mostly as a tail tool (only viewing the last few lines), you may be happy with small buffer usage values. If you use LogExpert for heavy 'offline' analysis of large log files, you should try to increase buffer values (if you have enough RAM). The increased filtering speed is worth the RAM consumption. Trust me, your live will be easier a lot! ;)

## Multi threaded filter

If enabled, the filter function will use multiple threads. This can improve the speed of the filter. The real speed gain depends on the actual system (number of processors etc.). On my dual core notebook it's about twice as fast if the file is completely held in memory. When the file doesn't fit completely in memory (buffer settings), then multi threading can be even faster than twice. Because if  some threads are waiting for disk, the other ones can continue with filter searching in already loaded buffers.

Currently, the number of threads started for filtering is processor count + 2. Every thread will get a part of the logfile. When all threads have completed, the results are merged. Because every thread works on a different part of the logfile, the block size settings may affect the speed, if buffer purges/reloads occur while filtering.

## Legacy Filter

The old single thread legacy filter, very slow, only use if nothing else works

## File polling interval

You can adjust the polling interval. This is the interval a log file is checked for changes. In most situations you should have no reason to change the value.

The smallest allowed value is 20ms.