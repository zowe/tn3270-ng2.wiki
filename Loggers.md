If you need to increase logging to diagnose an issue, below is a list of the loggers used by this terminal

| log name | purpose |
|----------|---------|
| com.rs.tecore.message | Logs the network-level communication between terminal & server |
| com.rs.tecore.protocol | Logs the protocol parsing of bytes received by com.rs.tecore.message |
| com.rs.tecore.telnet | Logs the telnet handshake and any negotiation thereafter |
| com.rs.tecore.event | Logs handling of user-driven events (Mouse click, etc) |

These can be turned up or down in verbosity via the Zowe UI Logger:  https://github.com/zowe/zlux/wiki/Logging#logger-api

Ex. `ZoweZLUX.logger.setLogLevelForComponentName('com.rs.tecore.message',5);` where 5 is the highest level, and 0 is the lowest.