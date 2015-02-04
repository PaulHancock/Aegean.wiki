### v1.9rc1-104-gbfe836c [Feb 4 2015]

* SR6 - NEW!
 * Shrink Ray-6 is a command line wrapper for the new `AegeanTools.fits_interp` module
 * `SR6.py <inputfile> -f 10 -o <outputfile>` will decimated a file by sampling every 10th pixel
 * `SR6.py <inputfile> -x -o <outputfile>` will expand a file to full resolution using information stored in the fits header
 * `-m <filename>` will use the given file as a model to mask the output. Pixels which are masked in the model file will be masked in the output file. WCS is ignored, but pixel dimensions must be identical.
 * `-i [linear|nearest|cubic]` controls the interpolation method used. *linear* is default (and recommended), whilst *cubic* is unstable and time consuming.
 * `fits_interp` handles the compression/expansion of fits files using decimation and interpolation
   * when combined with BANE and Aegean `fits_interp` allows for a great reduction in the size of the background and noise images.

* BANE
 * added option `--compress` which will cause BANE to write background an noise images that are low resolution. The lower resolution does not destroy information as the previous 'full-resolution' maps are just interpolated versions of these lower resolution images.
   * `--compress`-ed images are smaller by a factor of about grid^2
    * `--compress`-ed images have correct WCS and can thus be used by any program that you would normally use
    * `--compress`-ed images have key words added to the fits header so that they can be expanded to 'full-resolution' images correctly
 * added option `--nomask` that will stop BANE from masking the output image to match the input image


* Aegean
 * `fits_image` has been modified to automatically detect files that have been created with `--compress` and will expand/interpolate them before loading.

### Earlier versions (prior to GitHub) are [[here|SVN-changelog]]