# **metfark** Meteorological File ARchive Kit

**THIS SYSTEM IS UNDER DEVELOPMENT**

The **metfark** Meteorlogical File Archive Kit provides users with a web-interface for specifying the information necessary to colocate NetCDF model forecast fiels with BUFR meteorological observations. 

The output products are:
1. The observation index, a system file containing a register of availiable observation files,
2. The model index, a system file containing a register of the available model files,
3. The colocation output, a XML file that contains detailed colocated data from one observation- and model- index,
4. The Table- and graphics- output file, which contains data from one or more colocation data sets.

The system contains a flexible parser that is used extensively. The resulting system is for instance capable of colocating **Radiosonde data** with **Ensemble forecasts**.

The metfark contains all code and setup instructions for installing and running the **metfark** on an Apache2 webserver on Ubuntu Xenial.

More information:
* [metfark **installation** documentation](installation)
* [notifications](notifications)

[RSS feed](https://github.com/FrankThomasTveter/metfark/wiki.atom)


