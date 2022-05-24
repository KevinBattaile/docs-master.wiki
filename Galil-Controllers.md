



# Galil EPICS IOC for NYX

The Galil EPICS IOC is implemented via two repositories: [Galil-3-0](https://gitlab.nsls2.bnl.gov/nyx/Galil-3-0) and [galil-mc](https://gitlab.nsls2.bnl.gov/nyx/galil-mc). 

Both are cloned locally on [xf19id1-ioc2](xf19id1-ioc2):

* `/epics/src/Galil-3-0`
* `/epics/src/galil-mc`

## Galil-3-0

`Galil-3-0` is the EPICS driver for several different [Galil](https://www.galil.com/) controllers. The original version of this repository can be found on [GitHub](https://github.com/motorapp/Galil-3-0).

It was developed by Mark Clift at the Australian Synchrotron. 

There are minor changes relative to the original repository:

* Customize `RELEASE` file to point to system-wide EPICS packages.
* Prevent uploaded configuration files to be burned.

The repository has two branches: `master` and `upstream`. The `master` branch contains the NYX changes, while the `upstream` branch points to the tip of the GitHub repository. When bringing upstream changes into the local repository, one can either merge `upstream` into `master` or rebase it.

## galil-mc

`galil-mc` is the actual EPICS IOC that implements the NYX motors. It depends on `Galil-3-0`. The local NYX repository is found [here](https://gitlab.nsls2.bnl.gov/nyx/galil-mc).

### Configuration Files

Galil configuration files are located in the [`galil-config`](https://gitlab.nsls2.bnl.gov/nyx/galil-mc/tree/master/galil-config) sub-folder. These files are loaded as-is into the controller on startup. When making changes to these files, please take care in keeping its structure. The IOC relies on `#THREADB`, `#THREADC`, etc, as well as `#AUTO` having the correct code for the homing routines.

### Overrides

Since the custom firmware used by NYX on the Galils is not specifically supported by `Galil-3-0`, a few databases need to be overridden in order to prevent Closed Loop settings from being clobbered. For example, when loading `Galil-3-0`'s [`galil_motor_extras.template`](https://gitlab.nsls2.bnl.gov/nyx/Galil-3-0/blob/master/3-6/GalilSup/Db/galil_motor_extras.template) in a startup script, one must also load the corresponding [`galil_motor_extras_override.template`](https://gitlab.nsls2.bnl.gov/nyx/galil-mc/blob/master/galilApp/Db/galil_motor_override.template) to prevent clobbering of PID loop settings.

### File Generation

For convenience, there is a file generator in the [`generate-files`](https://gitlab.nsls2.bnl.gov/nyx/galil-mc/tree/master/generate-files) sub-folder. The generator, `generate.py` reads from the `motors.xlsx` spreadsheet and creates both the startup scripts in `iocBoot` and the substitutions files in `galilApp/Db`.

The recommended workflow is as follows:

1. Make appropriate changes in `motors.xlsx`
2. Run `python3 generate.py` in the `generate-files` folder.
3. Commit all resulting changes

### Virtual Motors

Virtual motors (for slit pairs) are generated in terms of the features in `Galil-3-0`, not in terms of the EPICS motor record. Please refer to [`Galil-3-0`'s documentation](https://gitlab.nsls2.bnl.gov/nyx/Galil-3-0/blob/master/3-6/documentation/Galil%20EPICS%20configuration%20guide.pdf) for further information.