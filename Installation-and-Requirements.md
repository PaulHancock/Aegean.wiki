Download Aegean in one of the following ways:

1. Click [[Download Zip|https://github.com/PaulHancock/Aegean/archive/master.zip]] on the front page of the GitHub repo.
2. use git to clone the repository via `git clone https://github.com/PaulHancock/Aegean.git`
3. use pip via `pip install git+https://github.com/PaulHancock/Aegean.git`
4. download the repository using option 1 or 2 and then run `python setup.py install`

I recommend methods 3 or 4 as it will also install the dependencies and put the various scripts into your bin directory.

The dependencies are installed automatically but are listed here:

* numpy>=1.10
* scipy>=0.16
* astropy 2.x (not 3)
* pprocess>=0.5
* healpy >=1.10
* six>=1.11
* lmfit >=0.9.2

AegeanTools supports python 2.6 and pyhon 3.6, however if you are going to use python 3 then you'll have to install the `pprocess` module yourself using:
```
wget http://www.boddie.org.uk/python/downloads/pprocess-0.5.3.tar.gz
gunzip pprocess-0.5.3.tar.gz
tar -xvf pprocess-0.5.3.tar
cd pprocess-0.5.3
2to3 -w .
pip install .
```