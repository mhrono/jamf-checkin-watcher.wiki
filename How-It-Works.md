## On-Device Elements

### LaunchDaemon

The LaunchDaemon uses `WatchPaths` to monitor the Managed Preferences directory. When a change is made (such as a configuration profile coming down), the LaunchDaemon is triggered and runs the script. While this LaunchDaemon will trigger when `any` configuration profile is added or removed, the script it runs has handling to only run when needed.

### Script

The script checks for the preference of the workflow's associated configuration file. If it's not found, the script exists without taking any action.

Otherwise, it will use `defaults read` to determine what type of check-in to run:

- If the value is set to `default`, a standard check-in will be run.
- If the value is set to a number (like a policy ID), the script will call that policy ID explicitly. In order to ensure this runs successfully, make sure the device is in scope for that policy before it attempts to run.

Finally, the script will update inventory and set the `Room` inventory field to `none`, which drops the device out of scope for the configuration profile. The profile will be removed, and the device is back to its original state.

## Jamf Elements

### Smart Computer Group

By default, this workflow takes advantage of the `Room` field in a device's inventory record. If you're already using this field, you can easily modify the workflow to use another field, as long as it's supported as an additional parameter by the `recon` verb. To see which fields support this, run `sudo jamf help recon`.

You'll need a Smart Computer Group with the following criteria:

- Room is not (empty)
- Room is not `none`

![smart computer group criteria](https://github.com/mhrono/jamf-checkin-watcher/blob/master/smartGroupCriteria.png)

### Configuration Profile

The key to this workflow is the configuration profile. Use jamf's `Application & Custom Settings` payload to upload a plist containing your desired policy execution.

To create this plist, run `defaults write com.$orgName.checkin policyid $ROOM`.

This will take advantage of jamf's inventory substitution in configuration profiles, for more information about how this works, see [jamf's documentation](https://docs.jamf.com/10.22.0/jamf-pro/administrator-guide/Computer_Configuration_Profiles.html)

Substitute your org name, and either `default` for a standard check-in, or a specific policy ID number depending on what type of check-in you need.

Note: Be sure to use the same org name here as you do in your implementation script.

Once you have your plist created, grab it from `~/Library/Preferences/` and upload it to jamf in your profile.

![configuration profile payload](https://github.com/mhrono/jamf-checkin-watcher/blob/master/profilePayload.png)

Finally, scope your profile to the Smart Computer Group created above, and save.