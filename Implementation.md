## Setup

To begin using this in your environment, first create the Smart Computer Group and Configuration Profile as shown on [How It Works](https://github.com/mhrono/jamf-checkin-watcher/wiki/How-It-Works).

Next, download the `checkInWatcherCreator.sh` script and upload it to your jamf instance. Be sure to add your org name on line 7. The script will exit with a failure code if it is not set, as it's required in order to successfully build the LaunchDaemon and script.

Create a policy to run the script, and configure it to run on all devices you want to support with this workflow.

This script will:

- Create the script to run `jamf policy`
- Create and load the LaunchDaemon to watch for your configuration profile

As soon as those files are created on-device, you're ready to go!

## Normal Use

So, you've created your smart group and configuration profile, and run the creator script on all your devices. Now, you want to force a device to check in immediately. How do you do it?

It's simple! Go to the device you want to check in, and go to the `User & Location` tab. Click `Edit`, and then set the `Room` to either:

- `default` for a standard check-in
- A numeric policy ID for a specific policy

Once complete, click `Save`.

![jamf device inventory display](https://github.com/mhrono/jamf-checkin-watcher/blob/master/deviceInventory.png)

This device will now become in-scope for your configuration profile. The profile will be deployed to the device immediately over APNS. Within a few seconds, the LaunchDaemon will detect the plist and fire the script, which will then read the `Room` value and execute the appropriate check-in.

Finally, the device will update inventory to remove itself from scope for the profile, which will remove it and bring the device back to where it was. This can then be run again as many times as you need.

## What if I have a bunch of devices I need checking in?

You can use the jamf API to mass-update the `Room` value on multiple devices. I didn't have a need to do this, so I didn't script that. It would be fairly trivial to do so.

**Note:** Jamf's MDM queue has a built-in limitation of 100 push notifications (which includes profile deployments) per minute. If you're trying to do this on a large number of devices, it may take a bit to actually hit every device. Thanks to Bradley Chapman on the MacAdmins Slack for pointing this out!