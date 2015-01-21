Aegean reports errors for all parameters when possible.

### Parameters that have no reported errors:

Islands: 
* int_flux -> Unsure how to measure such an error
* peak_flux -> This is the brightest pixel
* ra, dec -> The location of the brightest pixel
* eta -> Calculated from peak_flux, and flood_clip, each of which have no uncertainty

Simples (Forced/Catalog measurement):
* ra,dec -> Copied from input file
* a,b,pa -> Copied from fits header

Components:
* background,local_rms -> taken from background and noise images at the location of the source

### Error calculation for island components:

Each component of an island is fit with six parameters (ra,dec,peak_flux,a,b,pa). The fitting is done in pixel coordinates, with constraints imposed to stop components from merging or wandering, and to prevent some very wrong answers. When Aegean is unable to determine an error range for a given parameter the value of -1 is used.

Reasons for not being able to determine an uncertainty:
* When the fitting procedure returns a parameter value that is equal to one of the upper/lower constraints.
* When an island has more components than allowed by the --maxsummits limit, only the first few components will be fit, the remaining components will have parameters that are estimated. The components that are not fit will have no reported errors for their parameters.
* If an island is sufficiently small it will either not be fit (estimated only), or it will be forced to be fit with the synthesized beam (a,b,pa are held constant).
* When the fitting procedure encounters an internal error.

Conversion of pixel based parameters to sky based parameters:
* ra,dec are converted using the function wcs.wcs_pix2world
  * err_ra is calculated as the great circle distance between ra and ra+err_ra after conversion to world coordinates as noted above
  * err_dec is calculated as per err_ra
  * err_ra, err_dec are forced to be greater than or equal to the minimum expected error as calculated by [[Condon (1997)|http://adsabs.harvard.edu/abs/1997PASP..109..166C]]

* peak_flux and err_peak_flux needs no conversion