**Self Service applications** are *optional* applications an organization offers users via Jamf Pro Self Service. While the user may opt to install the application, the administrator is responsible for patch management until the user opts to remove it.

To avoid confusing the user, Self Service should only display a single policy with clear information about what the policy will do. If an application is not installed, the policy should indicate it will *install* the application. If an application is already installed, the policy should indicate it will *remove* the application.

One of Apple's two supported methods of installation is drag-and-drop. Self Service management for drag-and-drop applications uses a combination of:

- One installer package
- Two Smart Groups
- Four policies
- One shell script

## Installer Package

Deploy all managed applications to the /Applications folder. Use Composer or another package building tool to build an installer (DMG or PKG). Upload the installer package to Jamf Pro.

![Package](images/package-applications.png)

## Removal Script

Add the "Remove Application" script to JSS Settings > Computer Management > Scripts.

	#!/bin/sh

	applicationPath="$4"
		
	echo "Removing application: $applicationPath"

	rm -Rf "$applicationPath"

	exit 0

## Smart Groups

Smart group names should only describe the collection of items they contain and be reusable. Don't name smart groups for the desired state you want to accomplish and don't name them for what they're missing.

### Smart Group 1: Mozilla Firefox Installed

Create a smart group identifying all Macs with any version of the software already installed.

![Mozilla Firefox Installed](images/smart-group-mozilla-firefox-installed.png)

### Smart Group 2: Mozilla Firefox Up-to-date

Create a smart group identifying all Macs where the application verion is up-to-date (meets the chosen supported version).

![Mozilla Firefox Up-to-date](images/smart-group-mozilla-firefox-up-to-date.png)

## Policies

Policies names should generally describe what they do and and be resuable. Don't include application version numbers, department names and similar limiting information in policy names and don't name them for the desired state you want to accomplish.

### Policy 1: Main - Mozilla Firefox

Create a policy to install the current version of baseline software.

1. General > Frequency > Ongoing.
2. General > Create a custom trigger name such as "Main-MozillaFirefox".
3. Packages > Add the installer package.
4. Scope the policy to All Computers.

![Main - Mozilla Firefox](images/policy-main-mozilla-firefox.png)

### Policy 2: Install Mozilla Firefox

Create a policy to install the baseline software.

1. General > Frequency > Ongoing.
2. Maintenance > Enable Update Inventory.
3. Files and Processes > Execute Command field > Enter:

		jamf policy -event Main-MozillaFirefox

4. Scope the policy to All Managed Clients or to a specific group. Exclude the Smart Group "Mozilla Firefox Installed".
5. Enable Self Service:  
  Button Name: Install  
  Description: "Installs Mozilla Firefox. IT will maintain software updates for you automatically. At any time, return to Self Service to remove the software."
6. User Interaction > Complete Message: "Mozilla Firefox is now installed."

![Install Mozilla Firefox](images/self-service-install-mozilla-firefox.png)

### Policy 3: Update Mozilla Firefox

Create a policy to install the baseline software.

1. General > Frequency > Ongoing.
2. Scripts > Add the "Remove Application" script.  
  Set the "Application Path" parameter field to "/Applications/Firefox.app".  
  Set its priority to "Before".
3. Maintenance > Enable Update Inventory.
4. Files and Processes > Execute Command field > Enter:

		jamf policy -event Main-MozillaFirefox

5. Scope the policy to the Smart Group "Mozilla Firefox Installed".  
  Exclude the Smart Group "Firefox Up-To-Date".

![Install Mozilla Firefox](images/policy-update-mozilla-firefox.png)

### Policy 4: Remove Mozilla Firefox

Create a policy to remove the baseline software.

1. General > Frequency > Ongoing.
2. Scripts > Add the "Remove Application" script. Set the "Application Path" parameter field to "/Applications/Firefox.app". Set its priority to "Before".
3. Maintenance > Enable Update Inventory.
4. Scope the policy to the Smart Group "Mozilla Firefox Installed".
5. Enable the policy for Self Service.  
  Button Name: Remove  
  Description: "Removes Mozilla Firefox. At any time, return to Self Service to install the software."

![Install Mozilla Firefox](images/self-service-remove-mozilla-firefox.png)

## Ongoing Maintenance

Jamf Pro needs no new Smart Groups or Policies to install software updates. When ready to deploy an update to a drag-and-drop application, update the following items:

1. Create a new installer package with the updated software.
2. Edit the Policy "Main - Mozilla Firefox" to install the new package.
3. Edit the Smart Group "Mozilla Firefox Up-To-Date" to use the new software version.