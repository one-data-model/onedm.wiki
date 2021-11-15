# Directives

Models that are proposed for adoption

1. Must validate against SDF
2. Should align to the alignment directives on this page

## Directives

1.  General naming directive
    1. switch.binary or binary.switch (operational state vs state.operational, sensor.voltage or voltage.sensor)
    2. Specialization: use both "." and "_" with different semantic meanings (subclassing w name) (keep part of name, replace part)
    3. define loose taxonomy, keep track of names (OneDM application layer dictionary, w brief descriptions). Use for input to translation process?
    4. Niklas write up on list

2. Time and duration are represented using ISO 8601 (or unix-time equivalent)
    1. Should not specify representation, but must have something 
    2. sdf:time, sdf:duration namespace "type"="sdf.time" (or sdfObject w right stuff, do specialization)
    3. Michael and Carsten have a look at date etc

3. License should be BSD-3-Clause, using the SPDX license identifier

4. Version should be _something_

5. (how to use enums for lists of states)



