<h1>Deployment</h1>
This page will guide you around the deployment of the Feren OS OEM Setup Shell to Feren OS or any other distribution.

## Installation
If you need to make any custom changes for your OS to any of the scripts involved in the OEM Setup process offered by this project, the best time to make those changes is before you install the scripts.

With that out of the way, the easiest way (for now) to install the oem-setup-shell project is to create a package out of it and install the newly created package. If you do not have a package creation tool on hand or your OS simply does not support any type of package file, just install the contents of the repository to your Root Partition.

An update will come in the future to add a command to the main folder of this repository for automatically creating a package out of the repository to make the process easier.

## Requirements
* For an easy method of deploying the OEM Setup Shell, grab and install this as well as the oem-setup-shell repository contents: https://github.com/feren-OS/oem-config

* You will also need to either have Plasma or Cinnamon installed as a desktop environment, as well as either LightDM or SDDM installed as the default DM before you reboot after having deployed OEM Setup to run on the next boot. If you need any other DEs or DMs, you will need to edit the oem-config-prepare command to add your customisations for your Desktop Environment and your DM, as well as adding any optional restrictions and such to the DE in that combination. If you do add any extra DE and DM support, however, a **Pull Request** to add that support to this project is always welcomed.

* SystemD, because the stuff that runs on bootup to prepare the Feren OEM Setup once deployed is all SystemD Services for now

* Calamares, obviously (it's also best to make use of the Calamares configs supplied with this repository as well for the best experience)

## Customising the script
Customising the script should be easy enough, simply make edits in the /usr/bin/ files as you read through the comments for how each step works in this process, and also make edits to either the plasma folder's contents if your DE of choice is Plasma or the cinnamon folder's contents if Cinnamon. If you have any questions, just ask in **Issues**.

## Deploying the OEM Setup once installed
Once the Feren OS OEM Setup Shell Project is installed to the system, make use of the oem-feren-prepare command from the installation of Feren OS oem-config (one of the requirements) to enable the initial SystemD services and have the OEM Setup scripts installed to run on the next bootup.

For best results, make sure your only user at this time has the user name of **'oem'** so that the OS can automatically remove the user on the next startup.

An update may also come in the future to make the 'oem' user removal run on the shutdown before the boot-up into OEM Setup instead of during that boot-up.

Assuming all of this has worked correctly, you should have OEM Setup running on the next bootup and should have Calamares running on a customised desktop immediately after the boot-up process.