**Baseline applications** are those applications an organization *requires* be installed on all devices or a group of devices. If a baseline application is not installed or is not up-to-date with the organization's preferred version, the device is considered "below baseline".

Use Jamf Pro to identify devices below baseline and automatically bring them up to the baseline.

One of Apple's two supported methods of installation is an Installer Package. Full management for Microsoft Office 2016 uses a combination of:

- One or more installer packages
- One script
- One configuration profile
- Two smart groups
- Three policies

## Installer Package

Microsoft delivers [Office 2016](https://go.microsoft.com/fwlink/?linkid=525133) as an Apple Installer package. Upload the package to Jamf Pro.

Optionally, volume license customers may want to add the Microsoft_Office_2016_VL_Serializer_2.0.pkg package from the Volume License Service Center to Jamf.

## Removal Script

Microsoft does not offer a removal tool. Add the "Remove Microsoft Office 2016" script to JSS Settings > Computer Management > Scripts.

	#!/bin/sh

	<<ABOUT_THIS_SCRIPT
	-----------------------------------------------------------------------

		Written by:William Smith
		Professional Services Engineer
		Jamf
		bill@talkingmoose.net
		https://github.com/talkingmoose/Jamf-Management-Templates
		
		Originally posted: October 9, 2017

		Purpose: Run this script as part of a Jamf Pro policy to remove
		Microsoft Office 2016 items installed by the Office installer.
		This does not remove preferences.

		Except where otherwise noted, this work is licensed under
		http://creativecommons.org/licenses/by/4.0/

		"Hey, let's be careful out there!"

	INSTRUCTIONS

		1) Log in to the Jamf Pro server.
		2) Navigate to JSS Settings > Computer Management > Scripts.
		3) Click the " + " button to create a new script with these settings:
		   Display Name: Remove Microsoft Office 2016
		   Category: <your choice>
		   Notes: Removes Microsoft Office 2016 applications
		   and supporting files.
		   Script: < Copy and paste this entire script >
		4) Save the script.
		5) Add the script to a policy or run using Casper Remote.
		6) Consult the policy log for results of the script.
		
	-----------------------------------------------------------------------
	ABOUT_THIS_SCRIPT

	# forcefully quits these running Microsoft app process
	# and deletes the application

	officeApplications[0]="Microsoft Word"
	officeApplications[1]="Microsoft Excel"
	officeApplications[2]="Microsoft PowerPoint"
	officeApplications[3]="Microsoft Outlook"
	officeApplications[4]="Microsoft OneNote"
	officeApplications[5]="Microsoft AutoUpdate"

	for anApp in "${officeApplications[@]}"
	do
		ps ax | grep -v grep | grep "$anApp" | cut -d' ' -f1 | xargs kill -9 2> /dev/null
		removeApp=$( rm -Rf "/Applications/$anApp.app" )
	done

	# remove additional Library files

	rm -Rf "/Library/Application Support/Microsoft"
	rm -Rf "/Library/PrivilegedHelperTools/com.microsoft.autoupdate.helpertool"
	rm -Rf "/Library/PrivilegedHelperTools/com.microsoft.office.licensingV2.helper"
	rm -Rf "/Library/Preferences/com.microsoft.office.licensingV2.plist"

	# remove package receipts

	pkgutil --forget com.microsoft.package.component
	pkgutil --forget com.microsoft.package.Fonts
	pkgutil --forget com.microsoft.package.Frameworks
	pkgutil --forget com.microsoft.package.Microsoft_AutoUpdate.app
	pkgutil --forget com.microsoft.package.Microsoft_Excel.app
	pkgutil --forget com.microsoft.package.Microsoft_OneNote.app
	pkgutil --forget com.microsoft.package.Microsoft_Outlook.app
	pkgutil --forget com.microsoft.package.Microsoft_PowerPoint.app
	pkgutil --forget com.microsoft.package.Microsoft_Word.app
	pkgutil --forget com.microsoft.package.Proofing_Tools
	pkgutil --forget com.microsoft.pkg.licensing
	pkgutil --forget com.microsoft.pkg.licensing.volume

	exit 0

## Configuration Profile

Configuration profile names should only describe their settings.

Create a configuration profile to manage how Microsoft AutoUpdate checks for updates. The "AutomaticDownload" will silently download and install available updates or prompt users to quit running applications before applying the updates.

1. General > Distribution Method > Install Automatically.
2. General > Level > Computer Level.
3. Custom Settings > Preference Domain: com.microsoft.autoupdate2
4. Upload the following plist file:

		&lt;?xml version="1.0" encoding="UTF-8"?&gt;
		&lt;!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd"&gt;
		&lt;plist version="1.0"&gt;
		&lt;dict&gt;
			&lt;key&gt;HowToCheck&lt;/key&gt;
			&lt;string&gt;AutomaticDownload&lt;/string&gt;
		&lt;/dict&gt;
		&lt;/plist&gt;

4. Scope the policy to the Smart Group "Microsoft Office 2016 Installed".

![Microsoft AutoUpdate](images/configuration-profile-microsoft-autoupdate.png)

## Smart Groups

Smart group names should only describe the collection of items they contain and be reusable. Don't name smart groups for the desired state you want to accomplish and don't name them for what they're missing.

### Smart Group 1: Microsoft Offic 2016 Installed

Create a smart group identifying all Macs with any version of the software already installed. Office 2016 is a suite of applications; choose one application that indicates the suite is installed. Devices may have more than one major version of Office installed. Include the major version number for Office 2016 ("Application version like 15.").

![Microsoft Office 2016 Installed](images/smart-group-microsoft-office-2016-installed.png)

### Smart Group 2: Microsoft Office 2016 Up-to-date

Create a smart group identifying all Macs where the application verion is up-to-date (meets the chosen baseline version). Include the major version number for Office 2016 ("Application version like 15.").

![Microsoft Office 2016 Up-to-date](images/smart-group-microsoft-office-2016-up-to-date.png)

## Policies

Policies names should generally describe what they do and and be resuable. Don't include application version numbers, department names and similar limiting information in policy names and don't name them for the desired state you want to accomplish.

### Policy 1: Main - Microsoft Office 2016

Create a policy to install the current version of Microsoft Office 2016.

1. General > Frequency > Ongoing.
2. General > Create a custom trigger name such as "Main-MicrosoftOffice2016".
3. Packages > Add the installer package(s).
4. Scope the policy to All Computers.

![Main - Microsoft Office 2016](images/policy-main-microsoft-office-2016.png)

### Policy 2: Install Microsoft Office 2016

Create a policy to install Microsoft Office 2016.

1. General > Frequency > Ongoing.
2. General > Trigger > Check-in.
3. Maintenance > Enable Update Inventory.
4. Files and Processes > Execute Command field > Enter:

		jamf policy -event Main-MicrosoftOffice2016

5. Scope the policy to All Managed Clients or to a specific group.  
  Exclude the Smart Group "Microsoft Office 2016 Installed".
6. User Interaction > Complete Message: "Microsoft Office 2016 is now installed."

![Install Microsoft Office 2016](images/policy-install-microsoft-office-2016.png)

### Policy 3: Remove Microsoft Office 2016

Create a policy to install the baseline software.

1. General > Frequency > Ongoing.
2. Scripts > Add the "Remove Microsoft Office 2016" script.  
  Set its priority to "Before".
3. Maintenance > Enable Update Inventory.
4. Enable the policy for Self Service.  
	Button Name: Remove  
	Description: "Removes Mozilla Firefox. At any time, return to Self Service to install the software."
5. Scope the policy to users or user groups authorized to remove baseline software.

![Remove Microsoft Office 2016](images/policy-remove-microsoft-office-2016.png)

### Policy 4: Report Microsoft Office 2016 version

This template uses a configuration profile to keep Microsoft Office 2016 up to date. A configuration profile will not update the device record in Jamf Pro to indicate the software is current. Create a policy to update inventory daily when the software falls below baseline.

1. General > Frequency > Once every day.
2. General > Trigger > Check-in.
3. Maintenance  > Enable Update Inventory.
4. Scope the policy to the Smart Group "Microsoft Office 2016 Installed".  
	Exclude the Smart Group "Microsoft Office 2016 Up-To-Date".

![Report Microsoft Office 2016 version](images/policy-report-microsoft-office-2016-version.png)

## Ongoing Maintenance

Jamf Pro needs no new Smart Groups or Policies to install software updates. When ready to deploy an update to a drag-and-drop application, update the following items:

1. Create a new installer package with the updated software.
2. Edit the Policy "Main - Microsoft Office 2016" to install the new package.
3. Edit the Smart Group "Microsoft Office 2016 Up-To-Date" to use the new software version.