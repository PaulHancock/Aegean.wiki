Download Aegean in one of two ways:

1. Click [[Download Zip|https://github.com/PaulHancock/Aegean/archive/master.zip]] on the front page of the GitHub repo.
2. use git to clone the repository via `git clone https://github.com/PaulHancock/Aegean.git`

I recommend method 2, since it will allow you to easily update (`git pull`), and move to the development branch (`git checkout dev`) very easily. Moving to the development branch can be very useful if you are reporting bugs as it will allow you to test the fixes that I have made (and report further bugs ><).

There is no install scripts to run for Aegean, once you clone it you are ready to go. Having said this, there are  a number of python modules that are required to run the different components of Aegean. They are listed below.

Aegean requires the following modules:
* [[astropy |http://www.astropy.org/]] (0.3+)
* pprocess (included)
* sqlite3
* numpy (1.7+)
* scipy (developed on 0.12.1 but probably works on much earlier versions)
* lmfit (0.81+ install via pip)
* scikit-learn (only for priorized fitting, install via pip as ``sklearn``)

BANE requires:
* [[astropy |http://www.astropy.org/]] (0.3+)
* pprocess (included)
* numpy (1.7+)
* scipy (0.12.1)

MIMAS requires:
* [[astropy |http://www.astropy.org/]] (0.3+)
* numpy (1.7+)
* healpy (1.8.1)
* pyfits (3.3 - healpy won't use astropy.io.fits so you have to install them both!)

All of which are either included or easily installed using `pip`.
