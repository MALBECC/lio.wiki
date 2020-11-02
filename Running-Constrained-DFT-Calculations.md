LIO has the capability of running CDFT calculations. As of 2020, this feature is only available in the develop branch, and spin constraints are still somewhat experimental.

## Preparing inputs for simple CDFT
In order to run simple CDFT calculations, the following block must be added to the input file _outside_ the &lio namelist:

```
{CDFT}
N_REGIONS DO_CHARGE DO_SPIN
REGION1_NATOMS REGION1_CHARGE REGION1_SPIN
REGION2_NATOMS REGION2_CHARGE REGION2_SPIN
REGIONN_NATOMS REGIONN_CHARGE REGIONN_SPIN
REGION1_ATOM1 REGION1_ATOM2 REGION1_ATOM3 REGION1_ATOMN
REGION2_ATOM1 REGION2_ATOM2 REGION2_ATOM3 REGION2_ATOMN
REGIONN_ATOM1 REGIONN_ATOM2 REGIONN_ATOM3 REGIONN_ATOMN
{END}
```

N_REGIONS indicates the number of regions in which to separate the molecule, while DO_CHARGE and DO_SPIN should be 1 if charge and/or spin constraints are desired, or 0 otherwise. REGIONX_NATOMS indicates the number of atoms in a given region, while _CHARGE and _SPIN are the charge and spin constraint values. Those values must be provided even if, for example, a spin constraint is not desired (i.e. providing a dummy 0.0 or any other number). REGIONX_ATOMY are numbers, which indicate the atom index belonging to a given region. 

As an example, supose we have the HSOH system, and we wish to constraint the charge of the HS region to 0.5. A possible input file:

```
{CDFT}
1 1 0
2 0.5 0.0
1 2
{END}
```

We can also define both regions, i.e. setting the -OH fragment charge to -0.5:

```
{CDFT}
1 1 0
2  0.5 0.0
2 -0.5 0.0
1 2
3 4
{END}
```

Which produces the same output as the previous input. If the regions provided in the input DO NOT include all of the system's atoms, LIO will automatically generate an additional region including those atoms. See /test/08_CDFT for another example.