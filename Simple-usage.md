Suggested basic usage (with mostly default parameters):

`python aegean.py RadioImage.fits --out=Catalog.vot`

Usage and short description can be obtained via `python aegean.py`, which is replicated below.

```
aegean:INFO This is Aegean v1.9.5-0-gd86d0e9-(2015-05-14)
Usage: aegean.py [options] FileName.fits

Options:
  -h, --help            show this help message and exit
  --find                Source finding mode. [default: true, unless --save or
                        --measure are selected]
  --cores=CORES         Number of CPU cores to use for processing [default:
                        all cores]
  --debug               Enable debug mode. [default: false]
  --hdu=HDU_INDEX       HDU index (0-based) for cubes with multiple images in
                        extensions. [default: 0]
  --out=OUTFILE         Destination of Aegean catalog output. [default:
                        stdout]
  --table=TABLES        Additional table outputs, format inferred from
                        extension. [default: none]
  --tformats            Show a list of table formats supported in this
                        install, and their extensions
  --forcerms=RMS        Assume a single image noise of rms, and a background
                        of zero. [default: false]
  --noise=NOISEIMG      A .fits file that represents the image noise (rms),
                        created from Aegean with --save or BANE. [default:
                        none]
  --background=BACKGROUNDIMG
                        A .fits file that represents the background level,
                        created from Aegean with --save or BANE. [default:
                        none]
  --autoload            Automatically look for background, noise, and region
                        files using the input filename as a hint. [default:
                        False]
  --maxsummits=MAX_SUMMITS
                        If more than *maxsummits* summits are detected in an
                        island, no fitting is done, only estimation. [default:
                        no limit]
  --seedclip=INNERCLIP  The clipping value (in sigmas) for seeding islands.
                        [default: 5]
  --floodclip=OUTERCLIP
                        The clipping value (in sigmas) for growing islands.
                        [default: 4]
  --beam=BEAM           The beam parameters to be used is "--beam major minor
                        pa" all in degrees. [default: read from fits header].
  --telescope=TELESCOPE
                        The name of the telescope used to collect data.
                        [MWA|VLA|ATCA|LOFAR]
  --lat=LAT             The latitude of the tlescope used to collect data.
  --versions            Show the file versions of relevant modules. [default:
                        false]
  --island              Also calculate the island flux in addition to the
                        individual components. [default: false]
  --nopositive          Don't report sources with positive fluxes. [default:
                        false]
  --negative            Report sources with negative fluxes. [default: false]
  --region=REGION       Use this regions file to restrict source finding in
                        this image.
  --save                Enable the saving of the background and noise images.
                        Sets --find to false. [default: false]
  --outbase=OUTBASE     If --save is True, then this specifies the base name
                        of the background and noise images. [default: inferred
                        from input image]
  --measure             Enable forced measurement mode. Requires an input
                        source list via --input. Sets --find to false.
                        [default: false]
  --priorized=PRIORIZED
                        IN TESTING: Enable priorized fitting, with stage = n
                        [default=1]
  --ratio=RATIO         IN TESTING: the ratio of synthesized beam sizes (image
                        psf / input catalog psf). For use with priorized.
  --noregroup           IN TESTING: Do not regroup islands before priorized
                        fitting.
  --input=INPUT         If --measure is true, this gives the filename for a
                        catalog of locations at which fluxes will be measured.
                        [default: none]
```

Example usage:
* Blind source finding on an image and report results to stdout
  * `python aegean.py image.fits`
* Do a forced measurement of sources at positions given by catalog.txt (the first two columns of which are ra/dec in decimal degrees).
  * `python aegean.py --measure --input catalog.txt image.fits`
* Do source finding using a catalog input as the initial parameters for the sources
  * `python aegean.py --priorized 1 --input catalog.vot image.fits`
* Sourcefind and image and save results to a couple of tables
  * `python aegean.py --table catalog.csv,catalog.html,catalog.db image.fits`
* Sourcefind and image and report the components and islands that were found
  * `python aegean.py --table catalog.db,catalog.tex --island image.fits`
