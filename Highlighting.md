You can set up a list of keywords that will mark lines in the log file in different colors. Every time a keyword is found, the whole line will be colored as configured in the Highlight settings.

Choose "Highlighting and triggers" from the Options menu to see the following dialog:

<img width="578" height="443" alt="image" src="https://github.com/user-attachments/assets/f02422f8-38dd-4382-b880-7cf0bc8ed7d7" />

## Changing the Selection Highlight

It is possible to change the color of the selected line in the Highlight Settings, if "outline selected lines" is checked only a outline is displayed!

*Different Color for Selection*

<img width="1608" height="304" alt="grafik" src="https://github.com/user-attachments/assets/4ef0fe43-1cba-4724-ab72-8f51e2bb0c27" />

*Outline*

<img width="1096" height="301" alt="grafik" src="https://github.com/user-attachments/assets/7f0b43ca-008b-4224-a5c6-40bf8b39ab1a" />

## Adding an entry / Changing an entry

Adding or editing / changing an entry will display following dialog

<img width="586" height="459" alt="image" src="https://github.com/user-attachments/assets/399c31c0-f15d-40b2-a16d-233266090cb0" />

Within this dialog, the line match criteria, coloring and the actions can be configured. A preview label is also display to see how the matched line will look like.

### Line match criteria

<img width="586" height="459" alt="image" src="https://github.com/user-attachments/assets/399c31c0-f15d-40b2-a16d-233266090cb0" />

* A Search string can be entered
* Case sensitive if the search string should consider the character case 
* RegEx defines if the search string is a regular expression.

### Coloring

<img width="586" height="459" alt="image" src="https://github.com/user-attachments/assets/88e255fe-3c00-429e-b388-c5dd4003feac" />

* Foreground and Background color can be defined.
* Bold marks the entry "**BOLD**"
* Word Mode will display only the matched word instead of the complete row
* No Background will ignore the background color selection and will use the default color instead

### Action triggers
<img width="586" height="459" alt="image" src="https://github.com/user-attachments/assets/4412838a-66d6-44b5-b8d9-69cf6fa9c644" />

There are also 5 "actions" that can be triggered by keywords, these actions will be triggerd if the file changes:
|Actions|Description|
|---|---|
|Set bookmark|A bookmark will automatically be set on the line containing the keyword. You can enter a comment for this bookmark. In the bookmark comment you can use the following variables: <ul><li>%L = line number</li><li>%P =directory  path to file</li><li>%N = file name</li><li>%F = complete path incl. name</li><li>%E = file extension</li><li>%M = file name without extension</li><li>`{<regex>} {<replace>}`: Regex-Search/Replace operation will be done on the content of the current selected line.</li></ul>|
|Stop Follow Tail|Follow Tail" will be switched off as soon as the keyword is found on a line. This can be usefull to let LogExpert stop scrolling when something important is happening in the logfile.|
|Don't lit dirty LED|Lines containing the keyword will not lit the LED that indicates a "dirty" log file state. Useful for "unimportant" periodical log messages (connection pools, timing messages etc.)|
|Plugin|Launch a plugin. You can use built-in plugins or write your own plugin using the SDK.|
|Alert on Hit|You can choose a soundfile with a cooldown that is played on a search hit. The cooldown throttles the replay of the given soundfile. If no soundfile is selected the SystemSounds.Beep will be played. The cooldown can be deactivated with setting it to 0, this is NOT RECOMMENDED|

Note that the action triggers only work for new "incoming" log file content. In other words, the conditions for the actions triggers are only checked when a log file has been changed and only for the new appended lines.

## Removing an entry

Select the entry to be removed from the list. Then click on the "Delete" button.

## Entry order

You can change the order of the entries by using the "Up" and "Down" buttons. LogExpert will check the entries from top to bottom. As soon as a keyword matches a log line, the settings for this entry will be applied (the log line gets colored). If more keywords would match for the line, only the first wins.

# Grouping

You can create various sets of highlight settings. A set of highlight settings is called a "group". You can choose the current group with the combo box in the toolbar:

<img width="406" height="144" alt="image" src="https://github.com/user-attachments/assets/6e151826-ba4a-4ca8-a6da-73d2c580a6b3" />

Only the active group will be in effect. This allows fast switching of the file coloring depending on current needs or file types. You can also assign highlight groups for file types (via name pattern matching) in the settings.

Hint: Right-clicking the combo box will open the highlight settings.