# Logging
The log files are placed under `%appdata%/LogExpert/Logs` (For Systems Win7 or newer %appdata% is `c:\Users\<username>\AppData\Roaming`).

To change the LogLevel edit the LogExpert.exe.config and change minlevel to one of these `Trace|Debug|Info|Warn|Error|Fatal`
Example:
```XML
    <rules>
      <logger name="Program" minlevel="Debug" writeTo="logfile" />
      <logger name="*" minlevel="Debug" writeTo="logfile" />
    </rules>
```
# Event Log
If the program closes with the Windows Error Reporting then the error gets written to the Windows Event Log. You can access it by executing ´eventvwr´ on your PC. Then under ´Windows Logs -> Application´ should be two entries (With Source ´Application Error´ and ´.NET Runtime´) these contains the infos about the crash.