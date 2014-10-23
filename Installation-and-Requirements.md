Aegean requires the following modules:
* [[astropy |http://www.astropy.org/]] (0.3+)
* mpfit (included) 
* pprocess (included)
* sqlite3
* numpy (1.7+)
* scipy (developed on 0.12.1 but probably works on much earlier versions)
* healpy (1.8.1 for interaction with MIAMS)

BANE requires:
* [[astropy |http://www.astropy.org/]] (0.3+)
* pprocess (included)
* numpy (1.7+)
* scipy (0.12.1)
* blist (1.3.6)

MIMAS requires:
* [[astropy |http://www.astropy.org/]] (0.3+)
* numpy (1.7+)
* healpy (1.8.1)
* pyfits (3.3 - healpy won't use astropy.io.fits so you have to install them both!)

All of which are either included or easily installed using `pip`.
