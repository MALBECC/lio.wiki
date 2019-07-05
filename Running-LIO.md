# LIO as a standalone.
In order to run LIO as a standalone, at least two files are needed:
* One containing atomic coordinates in XYZ format, for example:

```
    3  
    Water Molecule   
    8   71.762448    35.512769     96.172805   
    1   70.885172    36.746272     95.119946   
    1   73.544272    35.969662     96.043066
```

* One containing the input options in an &lio namelist, for example:

    `&lio`
    `natom       = 3`
    `open        = f`
    `charge      = 0`
    `nunp        = 0`
    `writeforces = t`
    `mulliken    = t`
    `dipole      = t`
    `fukui       = t`
    `&end`

Please be aware that the XYZ file should contain _atomic numbers_(8,1,6) and not _atom names_(O,H,C). Then, after sourcing liohome.sh (`$ source /LIODIR/liohome.sh`), LIO can be used via liosolo program:

`$ liosolo -i inputfile.in -c crdfile.xyz`

# LIO with AMBER.



# LIO with GROMACS/HYBRID.