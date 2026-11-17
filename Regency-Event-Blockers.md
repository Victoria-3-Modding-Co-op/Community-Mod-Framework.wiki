## Overview
The **Regency Event Blocker** works by blocking the events `regency.1` and `regency.3` with country variables.

### The Following changes are made to the base game:
- Overwrite event `regency.1` to check for the variable `com_no_regencies` in both the `trigger` and `cancellation_trigger` of the event
- Overwrite event `regency.3` to check for the variable `com_extended_regency` in both the `trigger` and `cancellation_trigger` of the event
Setting either variable on the *country* scope will prevent the event from firing.

## Supporting Scripted Effects
### Management Effects:
- The effects `com_block_regencies` and `com_unblock_regencies` will set and remove the `com_no_regencies` variable respectively
- The effects `com_extend_regency` and `com_clear_regency_extension` will set and remove the `com_extend_regency` variable respectively

### Duration effects:
- `com_block_regencies_with_duration`
- `com_extend_regency_with_duration`

These effects allow users to assign a duration via the `duration` parameter. This is inserted into a `set_variable` effect and requires the syntax of:
```
duration = "<days|months|years> = <integer|script_value>"
```