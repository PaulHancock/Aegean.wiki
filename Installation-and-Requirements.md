Download Aegean in one of the following ways:

1. Click [[Download Zip|https://github.com/PaulHancock/Aegean/archive/master.zip]] on the front page of the GitHub repo.
2. use git to clone the repository via `git clone https://github.com/PaulHancock/Aegean.git`
3. use pip via `pip install git+https://github.com/PaulHancock/Aegean.git`
4. download the repository using option 1 or 2 and then run `python setup.py install`

I recommend methods 3 or 4 as it will also install the dependencies and put the various scripts into your bin directory.

The dependencies are installed automatically but are listed here:

* numpy>=1.16 (but <1.18 for python 2)
* scipy>=0.16
* astropy >=2 (but <3 for python 2)
* healpy >=1.10
* six>=1.11
* lmfit >=0.9.2 (but <1 for python 2)

AegeanTools supports python 2.7 and pyhon >=3.6.