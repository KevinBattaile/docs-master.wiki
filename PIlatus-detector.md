# Driver Deployment

The Pilatus Driver source code is deployed on `xf19id1-ioc2:/epics/src/areaDetector`, running Debian 10, which was populated as follows:

```bash
# Install dependencies
sudo apt install libcbf-dev libx11-dev libxext-dev

# Clone source (R3-7 is the most recent tag that depends on asyn R4-36, the version available as a Debian package)
cd /epics/src/areaDetector
git clone --branch R3-7 https://github.com/areaDetector/areaDetector .
git submodule update --init ADSupport ADCore ADPilatus

# Configure the build process
cd configure
./copyFromExample

# Uncomment the ADPILATUS line from configure/RELEASE.local

# Change the following lines in configure/CONFIG_SITE.local:
#    WITH_PVA = NO
#    WITH_QSRV = NO

# Change the following lines in configure/RELEASE_PRODS.local, ensure the order is as follows:
#    AREA_DETECTOR=/epics/src/areaDetector
#    ADSUPPORT=$(AREA_DETECTOR)/ADSupport
#    ADCORE=$(AREA_DETECTOR)/ADCore
#    SUPPORT=/usr/lib/epics
#    ASYN=$(SUPPORT)
#    AUTOSAVE=$(SUPPORT)
#    BUSY=$(SUPPORT)
#    CALC=$(SUPPORT)
#    SNCSEQ=$(SUPPORT)
#    SSCAN=$(SUPPORT)
#    DEVIOCSTATS=$(SUPPORT)
#    EPICS_BASE=/usr/lib/epics

# Change the following lines in configure/RELEASE_LIBS.local, ensure the order is as follows:
#    AREA_DETECTOR=/epics/src/areaDetector
#    ADSUPPORT=$(AREA_DETECTOR)/ADSupport
#    SUPPORT=/usr/lib/epics
#    ASYN=$(SUPPORT)
#    EPICS_BASE=/usr/lib/epics

# Comment out the single line in configure/RELEASE_SUPPORT.local

# Build
cd /epics/src/areaDetector
rm configure/RELEASE.local.linux-x86_64
make # this takes a long time
```

# IOC Deployment

The IOC's startup script lives at: https://gitlab.nsls2.bnl.gov/nyx/pilatus