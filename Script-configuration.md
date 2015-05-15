These are the supported options you can change in the KSPSBC.cs. Any other changes are at your own risk.

* `kspPath` -- Path to your KSP installation directory
* `warnOnMissingStateFile` -- Assert to flash the "Magazine Change" button if the state information created by the KSPSBC.dll plugin can't be found
* `getDeadzonesFromSettingsFile` -- Assert to acquire joystick deadzone values from the KSP settings.cfg file on script startup
* `enableStageLockWarning` -- Assert to light the "Chaff" button and flash the "Start" button when the stage lock is enabled in flight mode
* `displayDeadzoneAlerts` -- Turn on warning lights when the joysticks leave the deadzone. Modes:
    * `none` -- Turn off alerts
    * `toggleOn` -- Only alert when the steering/throttle locks are enabled
    * `toggleOff` -- Only alert when the steering/throttle locks are disabled
    * `both` -- Always alert when joysticks leave the deadzone
* `randomFlashingLights` -- Enable random flashing lights
    * `timeBetweenFlashesLow` -- Minimum time between random flashing lights (in milliseconds)
    * `timeBetweenFlashesHigh` -- Maximum time between random flashing lights (in milliseconds)