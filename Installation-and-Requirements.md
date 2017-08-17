Download Aegean in one of the following ways:

1. Click [[Download Zip|https://github.com/PaulHancock/Aegean/archive/master.zip]] on the front page of the GitHub repo.
2. use git to clone the repository via `git clone https://github.com/PaulHancock/Aegean.git`
3. use pip via `pip install git+https://github.com/PaulHancock/Aegean.git`
4. download the repository using option 1 or 2 and then run `python setup.py install`

I recommend methods 3 or 4 as it will also install the dependencies and put the various scripts into your bin directory.

The dependencies are listed below.

Aegean requires the following:
* python 2.6+ (2.7 recommended,  3.0+ not yet supported)
* [[astropy |http://www.astropy.org/]] (1.0)
* pprocess >= 0.5
* numpy >= 1.10
* scipy >=0.16
* lmfit >=0.9.2 (or 0.9.1 for python 2.6)

MIMAS requires the following which are not automatically installed with Aegean:
* healpy (1.8.1)
* pyfits (3.3 - healpy won't use astropy.io.fits so you have to install them both!)
