# Changelog

## 2026-12-27: replaced the PC script with a SmartThings rule

**Why:** SmartThings [moved its API to paid plans](https://community.smartthings.com/t/a-new-enhanced-smartthings-api-experience/309947).
Since 18 December 2026, every run of `oven_sync.ps1` on a free account fails with
`HTTP 402 PaymentRequiredError` ("exceeded its API quota").

**Fix:** a SmartThings Rule sets the clock from the SmartThings cloud. No PC,
script or paid plan needed. Create it at https://my.smartthings.com/advanced →
**Rules** → **Add Rule**, with these actions (replace `<oven-device-id>`, shown
under **Devices**):

```json
[{"every": {"specific": {"reference": "Midnight", "offset": {"value": {"integer": 185}, "unit": "Minute"}},
  "actions": [{"command": {"devices": ["<oven-device-id>"],
    "commands": [{"component": "main", "capability": "execute", "command": "execute",
      "arguments": [{"string": "/configuration/vs/0"},
                    {"map": {"x.com.samsung.da.currentTime": {"string": "2026-12-28T03:05:00"}}}]}]}}]}}]
```

It runs daily at 03:05 local time and sends `03:05:00`. The value needs a date,
but it's fixed and doesn't matter for the clock.

**Important:** give your SmartThings location a position (app → location
settings → Location). Without one it has no time zone and rules run on UTC.

**Removed:** the Windows scheduled task (`oven_sync.ps1 -Uninstall`, needs admin).
The script still works with a paid API plan.
