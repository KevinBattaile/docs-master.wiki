# NYX Virtual Motors

This page refers to the [`virtmotors`](https://gitlab.nsls2.bnl.gov/nyx/virtmotors) IOC, deployed on [`xf19id1-ioc2`](xf19id1-ioc2).

The following motors are implemented:

## Energy Motor

The "Energy" motor is implemented as a pure Motor Record virtual motor. It derives its readback from the DCM Bragg motor and, when driven, posts its setpoints to the DCM Bragg, Perp and Para motors.

## DCM 2nd Crystal bend

This virtual motor sets the same setpoint on both C2 Bend Motors and computes its readback as being the average of both C2 Bend Motors' readbacks.

## DCM Piezo Motors

A couple of virtual motors exist to drive the Fine Pitch and Fine Roll piezo motors in the DCM. The virtual motors have urad units and convert to and from Volts, which are used to drive the piezos.