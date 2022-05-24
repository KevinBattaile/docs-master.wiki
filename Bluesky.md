# NYX Bluesky and Jupyter

[bluesky](https://nsls-ii.github.io/bluesky/) is deployed at NYX on Workstation 3 (`xf19id1-ws3`).

## Jupyter notebook running as a system service

For convenience, there is a system service (run by `manage-iocs`) on `xf19id1-ws3` that runs a Jupyter notebook server that can be used by anyone.

Relevant files are in `/epics/iocs/notebook`. This folder is version controlled, the repository is [here](https://gitlab.nsls2.bnl.gov/nyx/notebook). You can find more information in that repository's README file.

In order to access the jupyter server, simply point a browser to [http://xf19id1-ws3:19000](http://xf19id1-ws3:19000).

If you want to run the jupyter server yourself on xf19id1-ws3, follow the instructions in the next "per-user" sections.

## Per-user: configuration files

IPython configuration files for bluesky are kept in a [GitHub repository](https://github.com/NSLS-II-NYX/profile_collection) (managed by the DAMA group, with a local copy [here](https://gitlab.nsls2.bnl.gov/nyx/profile_collection)).

On `xf19id1-ws3`, IPython profiles are kept in per-user folders:

    $HOME/.ipython/profile_collection

In order to update `profile_collection` to the latest version, run:

    cd $HOME/.ipython/profile_collection
    source /etc/profile.d/proxy.sh
    git pull

Jupyter kernels are kept in a system wide folder:

    /usr/share/jupyter/kernels/collection

The main version is kept in [this GitHub repository](https://github.com/NSLS-II-NYX/kernels) (maintained by the DAMA group, with a local fork [here](https://gitlab.nsls2.bnl.gov/nyx/kernels)).

## Per-user: initial Configuration

In order to run bluesky on `xf19id1-ws3`, first login with your user, navigate to the `~/.ipython` folder (create it if it doesn't exist) and clone the `profile_collection` repository there. The contents of that folder should be kept in sync with the GitHub repository.

## Per-user: Running in the terminal

Once the collection profile is located in the correct place, starting bluesky is a matter of simply issuing the `bsui` command in a terminal. This will launch an IPython interpreter with the configuration files automatically loaded.

## Per-user: running in a browser (Jupyter Notebook)

In order to take advantage of Jupyter Notebook, simply issue the `jupyter-bsui` command (which refers to the system command `/usr/local/bin/jupyter-bsui`) in a terminal. It will launch an instance of the Jupyter Notebook server.

Then, open a webbrowser and navigate to: http://localhost:8888

## Devices available in bluesky

As of Dec 2020, these devices are defined in Bluesky:

__Motors__

* Test Motor: `tstmtr.e`, `tstmtr.f`
* Beam Mask: `beam_mask.x`, `beam_mask.y`
* BPMs: `bpm1.x`, `bpm1.y`, `bpm2.x`, `bpm2.y`, `bpm3.x`, `bpm3.y`
* White-Beam Slits: 
  * Real Motors: `wb_slits.t`, `wb_slits.b`, `wb_slits.i`, `wb_slits.o`
  * Virtual Motors: `wb_slits.x_gap`, `wb_slits.x_ctr`, `wb_slits.y_gap`, `wb_slits.y_ctr`
* Mono-Beam Slits: 
  * Real Motors: `mb_slits.t`, `mb_slits.b`, `mb_slits.i`, `mb_slits.o`
  * Virtual Motors: `mb_slits.x_gap`, `mb_slits.x_ctr`, `mb_slits.y_gap`, `mb_slits.y_ctr`
* Mirror: `mirror.y`, `mirror.x`, `mirror.p`, `mirror.r`, `mirror.bnd1`, `mirror.bnd2`
* Double-Crystal Monocromator:
  * Real Motors: `dcm.bragg`, `dcm.perp`, `dcm.para`, `dcm.pitch`, `dcm.roll`, `dcm.yaw`, `dcm.c2_bnd1`, `dcm.c2_bnd2`, `dcm.c1_bnd`
  * Virtual Motors: `energy`

__Detectors__

* Cameras:
  * White-Beam (Cam:1): `cam_wb`
  * First DCM crystal (Cam:4): `cam_dcm_crystal`
  * YAG screen in Mono Beam (Cam:2): `cam_mb`
  * Mirror (Cam:3): `cam_mirror`
  * In-line sample view (Cam:5): `cam_sample_inline`
  * Sample view from below (Cam:6): `cam_sample_below`
* Ion Chambers: `ion1`, `ion2`
* Pin-Diode: `pin_diode`

## Scan examples in bluesky

There is a heavily commented example [here](https://gitlab.nsls2.bnl.gov/nyx/docs/blob/master/example.ipynb)










