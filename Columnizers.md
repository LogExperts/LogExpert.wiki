# Columnizers

A columnizer can split the logfile into well defined columns. So a columnizer must know the format of the logfile. Because there are many different logfile formats out there, LogExpert cannot handle all of them. But you can provide your own columnizer by writing a plugin.

To select a columnizer for the current log file Choose "Columnizer" from the Options menu.

![columnizer](https://github.com/user-attachments/assets/6f43422e-dc6b-4428-8c5e-8b659599761c)

If you check the "Apply to all open files" option, the selected columnizer will be applied to all open log files.

LogExpert stores a history of log files and its selected columnizers. So when you load a file again, the last selected columnizer is enabled automatically.

The Config button is only enabled if the Columnizer provides an own configuration dialog. The columnizers shipped with LogExpert don't have configuration dialogs.

## Timeshift support

A columnizer can optionally support timeshift. That means that the columnizer is capable of parsing the date/time values of a line in the logfile. The columnizer can add an offset to the displayed date/time value. Timeshift support is needed for the so called [Timeshift](https://github.com/LogExperts/LogExpert/wiki/Timeshift.htm) feature and for navigating via date/time control.

## Built-in columnizers

There are 4 built-in columnizers. 3 of them support [Timeshift](https://github.com/LogExperts/LogExpert/wiki/Timeshift.htm). 

## Timestamp columnizer

This columnizer splits the line into 3 fields: date, time and the rest of the log message. The columnizer expects a date at position 0 of the line followed by a time (separated by space). 

Following formats are recognized:

*  `dd.MM.yyyy HH:mm:ss.fff`
*  `dd.MM.yyyy HH:mm:ss,fff`
*  `dd.MM.yyyy HH:mm:ss`
*  `yyyy/MM/dd HH:mm:ss.fff`
*  `yyyy/MM/dd HH:mm:ss,fff`
*  `yyyy/MM/dd HH:mm:ss`
*  `yyyy.MM.dd HH:mm:ss.fff`
*  `yyyy.MM.dd HH:mm:ss,fff`
*  `yyyy.MM.dd HH:mm:ss`
*  `yyyy-MM-dd HH:mm:ss`
*  `yyyy-MM-dd HH:mm:ss.fff`
*  `yyyy-MM-dd HH:mm:ss,fff`
*  `dd MMM yyyy HH:mm:ss`
*  `dd MMM yyyy HH:mm:ss.fff`
*  `dd MMM yyyy HH:mm:ss,fff`
*  `dd.MM.yy HH:mm:ss.fff`
*  `yyyy-MM-dd HH:mm:ss:ffff`
 


Here you can see an example. The first screenshot shows the original log file content (as shown when using no columnizer). The second screenshot shows the same log file using the Timestamp columnizer.

![default_columnizer](https://github.com/user-attachments/assets/40ed388f-c788-4c75-86ac-6c4ad84cc886)
![timestamp_columnizer](https://github.com/user-attachments/assets/e036c35a-f6a3-48b1-a659-d1b0fa9f4b41)

## Webserver CLF columnizer

This columnizer expects lines to be formatted according the the CLF (Common logfile format) used by many web servers.

![clf](https://github.com/user-attachments/assets/e7919580-2371-4300-b258-fc1fc540a2b1)

## CSV Columnizer

The CSV Columnizer splits files with comma separated fields into columns. The number of columns is determined from the file content.

![CSV_Columnizer_example](https://github.com/user-attachments/assets/3c5cfb20-3f65-4380-b294-974709db90af)

You can configure the Columnizer by clicking the Config-Button on the Columnizer-Chooser dialog.

![CSV_Columnizer_Config](https://github.com/user-attachments/assets/1a8d909c-a0bb-49b7-bbe9-81be99b3eb39)

|Field|Description|
| Delimiter char | The character which separates the fields. In most CSV files this will be comma or semicolon. Excel uses a semicolon. |
| Quote char | The character which is used to quote fields, so it can contain delimiter chars in its content. Excel uses " (at least in the german version) |
| Escape char | Character letting insert quotation characters inside a quoted field. Excel uses " (at least in the german version) |
| Comment char | When a line starts with this character, its treated as non-existing |
| First line contains names | Check this option, if the first line in the file contains the names of the fields. The columns in LogExpert will be named like this field names. Also the first line isn't displayed as file content. |

## Log4j XML Columnizer

The Log4j XML Columnizer will parse log files produced by log4j when using XMLLayout. In XMLLayout every log entry is packed in a XML structure like this: 
```
<log4j:message><![CDATA[This is log message number 0]]></log4j:message>
  <log4j:locationInfo class="de.har.log4jtest.Main" method="main" file="Main.java" line="28"/>
</log4j:event>
```
The Columnizer can parse this XML structures and will display the log entries in a human readable way just like normal text log files:

![XMLColumnizer_Example](https://github.com/user-attachments/assets/6ac7b101-3271-41d1-bd06-0cb0739117bc)

In the Columnizer configuration you can select the field to display and the maximum length.

![XMLColumnizer](https://github.com/user-attachments/assets/f3a2d804-2a2f-4514-8c2f-73e9597aff95)

The Log4j XMl Columnizer source code is provided the LogExpert SDK. You can use it as a starting point to create XML Columnizers for other log file formats.