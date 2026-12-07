# TimedLogParser_Public
Public Documentation for the Timed Log Parser developed under the ITEA4 MONA LISA project.

## Transformations
Let us consider the following fictitious sequence of events, and walk through how the tool would transform them into Google Trace Events. Note that the example only handles one type of log structure - the actual software consumes multiple types of formats. But the characteristics seen below are common to most.
```
2026-01-01 14:35:40.152 [Kernel]        [Info] Startup sequence initiated.
2026-01-01 14:35:40.179 [Kernel]        [Info] Changing kernel State: Running
2026-01-01 14:35:40.200 [App]           [Info] Changing application State: Startup
2026-01-01 14:35:40.352 [Configuration] [Error] Could not load settings file - Using default options as fall-back.
2026-01-01 14:35:41:152 [TimeSync]      [Info] System time set to 12/6/2026 15:00:41
2026-12-06 15:00:41.179 [App]           [Info] Changing application State: Running
2026-12-06 15:00:41.199 [HeatSensor]    [Info] Heat: 52
2026-12-06 15:00:42.199 [HeatSensor]    [Info] Heat: 57
2026-12-06 15:00:43.199 [HeatSensor]    [Info] Heat: 62
2026-12-06 15:00:44.199 [HeatSensor]    [Info] Heat: 66
2026-12-06 15:00:45.199 [HeatSensor]    [Info] Heat: 66
2026-12-06 15:00:46.199 [HeatSensor]    [Info] Heat: 102
2026-12-06 15:00:47.199 [HeatSensor]    [Info] Heat: 122
2026-12-06 15:00:47.205 [HeatSensor]    [Warning] Heat levels over set limit. Emergency stop initiated.
2026-12-06 15:00:47.722 [Kernel]        [Error] Changing state: Stopped
```
### Instantaneous Events
The simplest type of events, which are produced for all log entries encountered. The name and category are derived from the source; typically a one-to-one mapping
from the label in the log entry.

`ph: "i"` is how google trace event denotes instant events. `ts: n` means that the event occurred <n> microseconds into the event time line. Microseconds are used as it is the coarsest timescale that GTE allows, whereas system logs are commonly using millisecond ranges.

`pid` and `tid` stand for process ID and thread ID respectively. Unless this mapping is provided explicitly, the system derives these using by a hash of the source name; information which is output by the system during runtime.

In the `args` field, the system provides the mapping between severity and priority which determines the label colour in certain visualisers, as well as the raw event message.

Below is an example of a purely instantaneous log entry.
```json
"traceEvents": [
    {
      "name": "Configuration",
      "cat": "system_log",
      "ph": "i",
      "ts": 200000,
      "pid": 6857,
      "tid": 6857,
      "args": {
        "level": "Warning",
        "severity_priority": 2,
        "severity_name": "WARNING",
        "message": "Could not load settings file - Using default options as fall-back."
      }
    },
```
### Counter Events
For counter events, GTE uses `ph: "C"`. Here, we have also used a symbolic value for process ID, instead of a number. The temperature is stored in the `args` block.
```json
    {
      "name": "Heat",
      "ph": "C",
      "ts": 29291100100040,
      "pid": "HeatSensor",
      "args": {
        "temperature": 52
      }
    },
```
