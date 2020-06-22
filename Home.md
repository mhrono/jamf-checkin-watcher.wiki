# Overview

This workflow consists of the following pieces:

- Script
- LaunchDaemon
- Smart Computer Group
- Configuration Profile
- Editable jamf inventory field

# The Problem

Jamf check-ins can happen as frequently as every 15 minutes. What happens if you want a policy to run sooner than that?

You could reach out to the user and ask them to run `sudo jamf policy`, but your users might not be local admins, or might not be familiar with using Terminal. With this, you can do it for them. Instantly.

# The Solution

Once you have the prerequisites in place, triggering a check-in is as simple as editing an inventory field on the device you want to touch.