# `xf19id1-ioc2` IOCs

Contains IOCs for Galil motor controllers and virtual motors.

## Directory structure

IOCs deployed on `xf19id1-ioc2` follow the following structure:

* EPICS modules available on Debian packages are installed via `apt` and deployed to the usual place, `/usr/lib/epics`.
* Source code for custom modules and IOCs are deployed to `/epics/src`.
* IOC configuration files for `manage-iocs` are located in `/epics/iocs`. There is one folder per IOC _instance_. The `/epics/iocs` folder is version controlled [here](https://gitlab.nsls2.bnl.gov/nyx/xf19id1-ioc2).

All folders and files in `/epics` are owned by the `softioc` user. All system services are run by the `softioc` user.


