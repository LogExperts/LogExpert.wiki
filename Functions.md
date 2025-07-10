Overview of functions
* File handling
* Search and Navigation

# File handling

## Loading files
Files can be loaded in 3 different ways:
* Passing the filenames as command line arguments when starting LogExpert 
* Using the 'Open...' item in the File menu or the Icon 
* Drag 'n' Drop the files onto LogExpert

LogExpert loads the complete file because it has to count the number of lines. If the file is very large LogExpert will purge unused lines out of the memory. If the purged lines are requested again (e.g. by scrolling through the log file), LogExpert will reload the content.

## Watching files

Every open file is watched for size modifications (the file is polled in 250 ms interval). As soon as the file size grows up, the new lines will be read. If the file size decreases (e.g. if the file is created anew), LogExpert starts to load the complete file again. If you use the MultiFile feature, this behaviour is slightly different. See [MultiFile](https://github.com/LogExperts/LogExpert/wiki/Functions/MultiFile.htm) chapter for more informations.

If the 'Follow tail' checkbox is checked, LogExpert will always show the new content by scrolling to the end of the logfile.

An activity level meter will show you how frequent the logfile is changed. 

The small LED on the right of the activity meter is the 'dirty LED'. This LED lits up when a log file content has changed and the tab window of the log file is not the active tab. It also lits up on the active tab if the log file content has changed and the Follow tail mode is switched off.

![led](https://github.com/user-attachments/assets/9a8f97f9-fb1c-4f4a-9f84-13dfabe5afbe)


## Follow tail state

In the [settings](https://github.com/LogExperts/LogExpert/wiki/Functions/Settings.htm) there's an option on the first page ("View settings) called "Show tail state on tabs". If this option is enabled, there's an additional LED on every tab. This LED lits up when Follow tail is active. The color can be choosen in the settings.

If Follow tail is switched off by a keyword trigger ([Highlighting and triggers](https://github.com/LogExperts/LogExpert/wiki/Functions/Highlighting.htm)), the LED lits yellow.
![FollowTail_Indicator](https://github.com/user-attachments/assets/e96a5012-37da-435c-af30-fdc9283ff987)

## If a file is missed

If an open file does not exist or is deleted while watching, LogExpert will try to re-open it for some seconds. If the file is still missed, LogExpert clears the window and displays an appropriate icon on the tab.
![file_not_found](https://github.com/user-attachments/assets/1bef6f94-6fe8-42ff-84cf-94699aebfa41)
LogExpert keeps watching for the file as long as the tab window is open. If the file appears again, it will be reloaded.

## Reloading files manually

You can always press the F5 key to reload a file manually.

## Renaming tabs

Double click a tab to rename it. Tab names will be saved in the [persistence](https://github.com/LogExperts/LogExpert/wiki/Functions/IDH_Topic180.htm) files.

# Search
Choose 'Search' from the View/Navigate menu or Press Ctrl-F to open the search dialog. 
![search_dlg](https://github.com/user-attachments/assets/cbcaa69b-d113-4e77-9b89-84b8b73fc065)

Simply enter your search item and press Enter (or click OK) to start the search. If the search item is found, the line containing the item is selected. If not, a 'not found' message is displayed on the status line.

After an item was found you can can use the F3 key to locate the next search hit. If the end of the file is reached, the search starts from the top. Use Shift-F3 to reverse the search direction.

You can also use [regular expressions](https://github.com/LogExperts/LogExpert/wiki/Functions/RegEx.htm) by selecting the "Regular Expression" option.

## Locating a line

'Go to line' from the View/Navigate menu (Ctrl-G) opens a simple dialog where you can enter a line number. Use this if you want to jump to a specific line.

## Normal navigation

Use the scrollbar or mouse wheel to navigate through the file. If you scroll to the end, the 'Follow tail' checkbox will be enabled automatically. If you scroll upwards the checkbox is disabled.

You can also use the usually keyboard commands for navigation:

| Keyboardcommand | Description |
| --- | --- |
| Arrow up/down | One line up or down |
| Ctrl +  Arrow up/down or Ctrl + Home/End | Jump to start/end of the logfile |
| PgUp/PgDown | Scroll one page up or down |
| Alt + PgUp/PgDown | Jump to prev/next [highlight](https://github.com/LogExperts/LogExpert/wiki/Functions/Highlighting.htm) entry |

## Adding blank lines

By pressing the Enter key you can double the height of the current line. This looks like a blank line. You can use this to get a better overview in logs or to group some lines. To remove a blank line use the Backspace key.

The blank lines will be saved in the [persistence](https://github.com/LogExperts/LogExpert/wiki/Functions/IDH_Topic180.htm) file. So make shure you have persistence enabled in the [settings](https://github.com/LogExperts/LogExpert/wiki/Functions/Settings.htm).