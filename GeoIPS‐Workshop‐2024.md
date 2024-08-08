# Schedule
## Thursday 8 August 

Day 1 Google Meet: [https://meet.google.com/pmh-tpjw-doz](https://meet.google.com/pmh-tpjw-doz), ‪(US) +1 919-525-2398‬ PIN: ‪777 163 753‬#

We will be splitting into the beginner and advanced tutorial tracks part way through the morning session.  Beginner tutorial will stay on the same link, and the advanced tutorial will use the day 2 link (after 1030 central time):

After 1030 Central time Day 1 advanced tutorial
* [https://meet.google.com/nyc-bdjn-ibq](https://meet.google.com/nyc-bdjn-ibq)  ‪(US) +1 717-827-7043‬ PIN: ‪733 567 772‬#


Slides:
* Chris S [GeoIPS Science and Tech Applications intro slides](https://docs.google.com/presentation/d/1lQtncGu8K5DBcMswmMU5zkyBpYkRo2YK/edit?usp=sharing&ouid=108324470141477755244&rtpof=true&sd=true)
* Jeremy [GeoIPS Advancements](https://docs.google.com/presentation/d/1L85pGnai0rDEEofVlnGR-iiBA8Y_jUa_bKRT4-Iyyg4/edit#slide=id.g2ef95b2e4bc_2_0)
* [GeoIPS Combined Tutorial Slides](https://docs.google.com/presentation/d/1N3GrW1GN74CHJxkp6edESqaYwd9FH-UrAlyVZsfqias/edit?usp=sharing)
* [GeoIPS Beginner Tutorial Slides](https://docs.google.com/presentation/d/151tR2hycoM3WqC9-7s9laMcCTZ9StY2fVLTpA_FwYBs/edit?usp=sharing)
* [GeoIPS Advanced Tutorial Slides](https://docs.google.com/presentation/d/1zvh7CrkPsjSmZDocBf7U6q4okyFAacHtQ6BiWQo1Bl0/edit?usp=sharing)

Schedule:
* **8am** - A/V Check in Room 235
* **8:30am** - Installation debugging, check-in & refreshments - with coffee! ☕
* **Morning (9-12)**: 
  * An overview of GeoIPS (15 minutes)
  * Introduction of new GeoIPS features including documentation and the new CLI (15 minutes)
  * Introductions to GeoIPS community members (15 minutes)
  * Introduce tutorial sessions and split groups into rooms based on attendance (5 minutes)
  * “Combined” GeoIPS tutorial (split into two rooms to run through this)
* **Afternoon (1:30-5:00)** parallel tutorial tracks for new users and for intermediate/advanced users:
  * New Users: Running GeoIPS and installing/implementing basic plugins within GeoIPS.
  * Intermediate/Advanced Users: Details on recent interface updates, and installation/implementation of advanced GeoIPS plugins.

## Friday 9 August

Day 2 Google Meet: [https://meet.google.com/nyc-bdjn-ibq](https://meet.google.com/nyc-bdjn-ibq)  ‪Or dial: ‪(US) +1 470-268-2329‬ PIN: ‪370 327 907‬#

Advanced Tutorial: [https://meet.google.com/syp-mvwk-gzr](https://meet.google.com/syp-mvwk-gzr)
Or dial: ‪(US) +1 717-827-7043‬ PIN: ‪733 567 772‬#

* **(9am-12; 1:30-5pm)** - Focus on one-on-one technical development sessions for both infrastructure development, and those interested in implementing their own functionality.

# Full GeoIPS Pre-installation

This year, in addition to the main GeoIPS code base, we require you to install two plugins that will be used as part of the tutorials. In total these packages will require **20 Gigabytes of space and around an hour to download and test**, so please budget your time and resources accordingly. Bandwidth at the conference site will be limited given the number of attendees, and hotel Wi-Fi is notoriously unreliable, so do this beforehand with a stable connection!

To install GeoIPS on your platform, follow the instructions at the appropriate link for the machine you will be using for the conference:
* For Linux users: https://github.com/NRLMMD-GEOIPS/geoips/blob/main/docs/source/starter/installation.rst
* Mac users: https://github.com/NRLMMD-GEOIPS/geoips/blob/main/docs/source/starter/mac_installation.rst
* Windows users: https://github.com/NRLMMD-GEOIPS/geoips/blob/main/docs/source/starter/windows_installation.rst
  * As a Windows user, you’ll need to enable the Windows Subsystem for Linux (WSL) which requires administrative privileges. **If you are on a work machine or GFE, contact your IT ASAP to get WSL set up**. Otherwise consider having a backup option available e.g., a personal laptop or server you can SSH into.

Once you have the main GeoIPS code installed, you’ll need to follow the directions to install the geoips_clavrx and data_fusion plugins, available at 
* https://github.com/NRLMMD-GEOIPS/geoips_clavrx#readme and 
* https://github.com/NRLMMD-GEOIPS/data_fusion#readme respectively.

If you are not sure what a plugin is or what they do, don’t worry—we'll be covering that in the tutorials!

Then we have one additional test dataset to download for the tutorials (~140MB), using these commands:

```
# Set all GeoIPS environment variables appropriately
cd $GEOIPS_TESTDATA_DIR
wget https://io2.cira.colostate.edu/s/gTLejKKgigbG7Pj/download/test_data_2024_tutorial.tgz
# --OR-- (only need wget or curl command)
curl https://io2.cira.colostate.edu/s/gTLejKKgigbG7Pj/download/test_data_2024_tutorial.tgz -o test_data_2024_tutorial.tgz
tar -xvzf test_data_2024_tutorial.tgz

```

If you run into any issues, please reach out to us on the GeoIPS Slack (https://geoips.slack.com/) and not by email. This will help us keep issues and questions consolidated.

Looking forward to seeing you all in Madison,
The GeoIPS Workshop Team

# Installation Update Commands

If you have already installed GeoIPS, please complete these commands to ensure you are fully up to date before the workshop.  Everyone will need to execute these commands immediately prior to the workshop, to ensure any last minute changes to the repos are reflected in your local install.

```
# Set all GeoIPS environment variables appropriately
conda activate geoips
git -C $GEOIPS_PACKAGES_DIR/geoips pull
pip install -e $GEOIPS_PACKAGES_DIR/geoips[doc,lint,test,debug]
git -C $GEOIPS_PACKAGES_DIR/geoips_clavrx pull
pip install -e $GEOIPS_PACKAGES_DIR/geoips_clavrx
git -C $GEOIPS_PACKAGES_DIR/data_fusion pull
pip install -e $GEOIPS_PACKAGES_DIR/data_fusion
create_plugin_registries
```
Additionally, if you have not downloaded the tutorial test datasets, please run these commands as well:
```
cd $GEOIPS_TESTDATA_DIR
wget https://io2.cira.colostate.edu/s/gTLejKKgigbG7Pj/download/test_data_2024_tutorial.tgz
# --OR-- (only need wget or curl command)
curl https://io2.cira.colostate.edu/s/gTLejKKgigbG7Pj/download/test_data_2024_tutorial.tgz -o test_data_2024_tutorial.tgz
tar -xvzf test_data_2024_tutorial.tgz
```


# Meeting Logistics
* Coffee will be available in the pre-function area outside of room 235 (SE corner of the building) all week.  Room 205 (SW corner of the building) is in close proximity just down the hall.
* A water-bottle filler is available right outside the restrooms.  Disposable water bottles will not be provided.
* Lunches are on your own.  There are a wide variety of food carts, indoor/outdoor dining at Memorial Union and restaurants all within walking distance (map will be provided).  Please be aware that you cannot bring food into the Pyle Center because of the city's health code.  (Drinks are okay.)
