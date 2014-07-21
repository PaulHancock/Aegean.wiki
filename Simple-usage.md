Usage and short description can be obtained via `python aegean.py`, which is replicated at the bottom of this page:

Suggested basic usage (with mostly default parameters):
`python aegean.py RadioImage.fits --out=Catalog.cat`

```
Usage: aegean.py [options] FileName.fits

Options:
  -h, --help            show this help message and exit
  --cores=CORES         Number of CPU cores to use for processing [default:
                        all cores]
  --debug               Enable debug log output
  --hdu=HDU_INDEX       HDU index (0-based) for cubes with multiple images in
                        extensions
  --outfile=OUTFILE     Destination of catalog output, default=stdout
  --table=OUT_TABLE     Destination of catalog table output. Format(s) infered
                        from extension(s):. xml/vot = VOTable, db/sqlite =
                        Sqlite database, reg = ds9 regions file, ann = kvis
                        annotation file. Default=None. multiple files can be
                        written eg: --table=out.reg,out.vot,src.db
  --rms=RMS             Assume a single image noise of rms, default is to
                        calculate a rms over regions of 20x20 beams
  --rmsin=RMSINFILE     A .fits file that represents the image rms, usually
                        created from --save_background.
  --bkgin=BKGINFILE     A .fits file that represents the background level,
                        usually created from --save_background.
  --maxsummits=MAX_SUMMITS
                        If more than *maxsummits* summits are detected in an
                        island, no fitting is done, only estimation. Default
                        is None = always fit
  --csigma=CSIGMA       The clipping value applied to the curvature map, when
                        deciding which peaks/summits are significant. Default
                        is None = calculate from image
  --seedclip=INNERCLIP  The clipping value (in sigmas) for seeding islands.
                        Default=5
  --floodclip=OUTERCLIP
                        The clipping value (in sigmas) for growing islands.
                        Default=4
  --beam=BEAM           The beam parameters to be used is "--beam major minor
                        pa" all in degrees. Default is to read from FITS
                        header.
  --file_version        show the versions of each file
  --save_background     save the background/rms/curvature maps to aegean-
                        background.fits, aegean-rms.fits, aegean-
                        curvature.fits and exit
  --catalog=CATFILE     Catalog of locations at which fluxes will be measured.
                        No source fitting is done. Many other options are
                        ignored. Expect ra/dec to be in decimal degrees.
                        Extensions determine format: .csv = assume comma
                        separated values and read first two columns, .cat =
                        read ra/dec from Aegean catalog file, other = assume
                        space separated file and read first two columns
  --island              list the integrated island flux as well as the fitted
                        component fluxes for each island
  --nopositive          don't return sources with positive fluxes
  --nonegative          don't return sources with negative fluxes
```