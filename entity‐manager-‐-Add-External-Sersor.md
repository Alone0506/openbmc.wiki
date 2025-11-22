## Summary
Add External Sensor

## Add json file
```json
{
    "Exposes": [
        {
            "Name": "TedTemp",
            "Units": "DegreesC",
            "MinValue": -16.0,
            "MaxValue": 111.5,
            "Timeout": 4.0,
            "Thresholds": [
                {
                    "Direction": "greater than",
                    "Name": "upper critical",
                    "Severity": 1,
                    "Value": 115
                },
                {
                    "Direction": "greater than",
                    "Name": "upper non critical",
                    "Severity": 0,
                    "Value": 110
                },
                {
                    "Direction": "less than",
                    "Name": "lower non critical",
                    "Severity": 0,
                    "Value": 5
                },
                {
                    "Direction": "less than",
                    "Name": "lower critical",
                    "Severity": 1,
                    "Value": 0
                }
            ],
            "Type": "ExternalSensor"
        }
    ],
    "Name": "Ted",
    "Probe": "TRUE",
    "Type": "Board"
}
```

## Reference
- [openbmc 之 entity-manager 是如何工作的](https://blog.xzr.moe/archives/489/)
- [ExternalSensor in dbus-sensors](https://github.com/openbmc/docs/blob/master/designs/external-sensor.md)