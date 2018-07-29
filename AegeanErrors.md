Aegean reports errors for all parameters when possible.

### Parameters that have no reported errors:

Islands: 
* int_flux -> Unsure how to measure such an error
* peak_flux -> This is the brightest pixel
* ra, dec -> The location of the brightest pixel
* eta -> Calculated from peak_flux, and flood_clip, each of which have no uncertainty

Components (when `--priorize` is used):
* a,b,pa -> Copied from fits header

Components (always):
* background,local_rms -> taken from background and noise images at the location of the source
* psf_a, psf_b, psf_pa -> Calculated from fits header, from psf image, or from `--telescope`

### Error calculation for island components:

Each component of an island is fit with six parameters (ra,dec,peak_flux,a,b,pa).
The fitting is done in pixel coordinates, with constraints imposed to stop components from merging or wandering, and to prevent some very wrong answers.
The covariance of the data is taken into account by assuming that the the covariance of pixels within the island is equal to the point spread function (psf/synthesized beam), scaled by the local noise.
A covariance matrix is calculated and used in the residual function that is used by the fitting routine (lmfit), this gives the best estimate of the parameter uncertainties.
See [[paper 2|http://adsabs.harvard.edu/abs/2018PASA...35...11H]] for an in depth discussion about how the errors are calculated as of Aegean 2.0.
When Aegean is unable to determine an error range for a given parameter the value of -1 is used.


Reasons for not being able to determine an uncertainty:
* When the fitting procedure returns a parameter value that is equal to one of the upper/lower constraints.
* When an island has more components than allowed by the `--maxsummits limit`, only the first few components will be fit, the remaining components will have parameters that are estimated. The components that are not fit will have no reported errors for their parameters.
* If an island is sufficiently small it will either not be fit (estimated only), or it will be forced to be fit with the synthesized beam (a,b,pa are held constant).
* When the fitting procedure encounters an internal error.

Conversion of pixel based parameters to sky based parameters:
* ra,dec are converted using the function wcs.wcs_pix2world
  * err_ra is calculated as the great circle distance between ra and ra+err_ra after conversion to world coordinates as noted above
  * err_dec is calculated as per err_ra
* peak_flux and err_peak_flux needs no conversion
* a is calculated as the great circle distance between the location (ra,dec) and a point that is a distance 'a' away in the direction 'pa' after conversion to world coordinates
  * err_a is calculated as above but with the distance being a+err_a
* b,err_b,pa,err_pa are calculated in a similar way to a and err_a
* int_flux is calculated as (peak_flux x a x b)/(bmaj x bmin) where bmaj/bmin are the beam major/minor axes
  * err_int_flux is the quadrature sum of err_a,err_b,err_peak_flux. If one or more of these err_ parameters are -1 then they are replaced with zero.
  * err_int_flux will be zero if all of err_a, err_b, and err_peak_flux are -1. err_int_flux will never be less than zero.
