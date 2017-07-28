Suggested basic usage (with mostly default parameters):

`aegean RadioImage.fits --table=Catalog.fits`

Usage and short description can be obtained via `aegean`, which is replicated below.

```
aegean:INFO This is Aegean 2.0b177-(2017-07-28)
Usage: aegean [options] FileName.fits

Options:
  -h, --help            show this help message and exit
  --find                Source finding mode. [default: true, unless --save or
                        --measure are selected]
  --cores=CORES         Number of CPU cores to use for processing [default:
                        all cores]
  --debug               Enable debug mode. [default: false]
  --hdu=HDU_INDEX       HDU index (0-based) for cubes with multiple images in
                        extensions. [default: 0]
  --out=OUTFILE         Destination of Aegean catalog output. [default: No
                        output]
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
  --psf=IMGPSF          A .fits file that represents the local PSF.
  --autoload            Automatically look for background, noise, region, and
                        psf files using the input filename as a hint.
                        [default: don't do this]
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
  --lat=LAT             The latitude of the telescope used to collect data.
  --slice=SLICE         If the input data is a cube, then this slice will
                        determine which slice will be processed by aegean
  --versions            Show the file versions of relevant modules. [default:
                        false]
  --island              Also calculate the island flux in addition to the
                        individual components. [default: false]
  --nopositive          Don't report sources with positive fluxes. [default:
                        false]
  --negative            Report sources with negative fluxes. [default: false]
  --blankout            Create a blanked output image. [Only works if
                        cores=1].
  --region=REGION       Use this regions file to restrict source finding in
                        this image.
  --nocov               Don't use the covariance of the data in the fitting
                        proccess. [Default = False]
  --condon              replace errors with those suggested by Condon'97.
                        [Default = False]
  --save                Enable the saving of the background and noise images.
                        Sets --find to false. [default: false]
  --outbase=OUTBASE     If --save is True, then this specifies the base name
                        of the background and noise images. [default: inferred
                        from input image]
  --measure             Enable forced measurement mode. Requires an input
                        source list via --input. Sets --find to false.
                        [default: false]
  --priorized=PRIORIZED
                        Enable priorized fitting, with stage = n [default=1]
  --ratio=RATIO         The ratio of synthesized beam sizes (image psf / input
                        catalog psf). For use with priorized.
  --noregroup           Do not regroup islands before priorized fitting.
  --input=INPUT         If --measure is true, this gives the filename for a
                        catalog of locations at which fluxes will be measured.
                        [default: none]
  --catpsf=CATPSF       A psf map corresponding to the input catalog. This
                        will allow for the correct resizing of sources when
                        the catalog and image psfs differ.
```

### Example usage:
The following commands can be run from the Aegean directory right out of the box, since they use the test images that are included with Aegean.

* Blind source finding on a test image and report results to stdout
  * `aegean Test/Images/1904-66_SIN.fits`
* As above but put the results into a text file
  * `aegean Test/Images/1904-66_SIN.fits --table out.csv`
* For a more detailed, and portable file format you should use a table output such as
  * `aegean Test/Images/1904-66_SIN.fits  --table out.vot`
  * The above creates a file `out_comp.vot` for the components that were fit
* Do source finding using a catalog input as the initial parameters for the sources
  * `aegean --priorized 1 --input out_comp.vot Test/Images/1904-66_SIN.fits`
* Source-find an image and save results to multiple tables
  * `aegean --table catalog.csv,catalog.vot,catalog.fits Test/Images/1904-66_SIN.fits`
* Source-find an image and report the components and islands that were found
  * `aegean --table catalog.vot --island Test/Images/1904-66_SIN.fits`
  * The above creates two files: `catalog_comp.vot` for the components, and `catalog_isle.vot` for the islands. The island column of the components maps to the island column of the islands.