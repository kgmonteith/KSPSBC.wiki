These are the supported options you can change in the KSPSBC.cs. Any other changes are at your own risk.

* `kspPath`&mdash;Path to your KSP installation directory

        `const bool enableStageLockWarning = true;
        const bool useExtendedFunctionKeys = false; // Not implemented properly this release, wait for it
        const bool getDeadzonesFromSettingsFile = true;
        const bool warnOnMissingStateFile = true;

        InputAlertMode displayInputAlerts = InputAlertMode.both; // options: none, toggleOn, toggleOff, both

        const bool randomFlashingLights = true; // turn on random flashing in flight mode, for TOTAL IMMERSION
        const int timeBetweenFlashesHigh = 40 * 1000; // milliseconds
        const int timeBetweenFlashesLow = 20 * 1000; // milliseconds`