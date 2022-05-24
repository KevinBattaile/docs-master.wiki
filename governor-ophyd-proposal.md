# Proposal for an ophyd object API for the Governor

## Changes in the Governor IOC

#### New PV behavior

* `{Gov:Human}Cmd:Go-Cmd` will accept put-complete. A caput with put-complete will only return once the transition finishes.

#### New PVs

* `{Gov}Sts:Configs-I`: list of all state machines (e.g. `["Human", "Robot"]`)
* `{Gov:Human}Sts:States-I`: a sorted list of state names (e.g. `["M", "SA", "SE"]`)
* `{Gov:Human}Sts:Devs-I`: a sorted list of all device names (e.g. `["bs", "dc", "li"]`)
* `{Gov:Human}Sts:State-I`: the name of the current state (e.g. `"M"`)
* `{Gov:Human}Sts:Reach-I`: a list of all currently reachable states (e.g. `["SE", "DA"]`)
* `{Gov:Human}Sts:Busy-Sts`: `1` if performing a transition, `0` otherwise
* `{Gov:Human-Dev:bs}Sts:Tgts-I`: a list of device targets (e.g. `["In", "Out"]`)

#### Renamed PVs

In order to ease the development on the ophyd side, limit PVs will be renamed from `{Gov:Human-St:SE}LLim:bs-Pos` to `{Gov:Human-Dev:bs}SE:LLim-Pos`

## Ophyd object

The ophyd object will be built dynamically at startup time. It will read the new metadata PVs above and build a `Governors` object. This object will look like this (all leaf nodes are either `EpicsSignal` or `EpicsSignalRO`, unless otherwise noted):

#### Global metadata and control

* `govs.configs`: list of available State Machines
* `govs.config`: State Machine selection (which State Machine to use)
* `govs.active`: toggle active/inactive

#### Per-state-machine metadata

* `govs.gov.Robot.state`: name of the current state
* `govs.gov.Robot.states`: list of all existing state names
* `govs.gov.Robot.reachable`: list of all reachable states from the current state
* `govs.gov.Robot.devices`: list of all device names
* `govs.gov.Robot.dev.bsy.targets`: list of all target names for `bsy`

#### Per-state-machine configuration

* `govs.gov.Robot.dev.bsy.target_Down`: the position of the `Down` target of the `bsy` device
* `govs.gov.Robot.dev.bsy.at_SE.low`: the low limit of the `bsy` device when in state `SE`
* `govs.gov.Robot.dev.bsy.at_SE.high`: the high limit of the `bsy` device when in state `SE`

#### Changing states

The State Machine object implements from `PVPositionerPC`, so in order to change states, one can simply do:

`RE(bps.abs_set(govs.gov.Robot, 'SE', wait=True))`

