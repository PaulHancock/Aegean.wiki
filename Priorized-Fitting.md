This functionality is designed to take an input catalog of sources (previously created by Aegean), and use the source positions and morphologies to measure the flux of these sources within an image.


When ``--priorized x`` is invoked the following will happen:
* input catalog is read from the file specified by ``--input``. This file needs to contain all the properties of a source, including island numbers and uuids. The easiest way to make these files is to just take the output from Aegean and modify it as needed.
* The sources within the catalog are regrouped. The regrouping will recreate islands of sources based on their positions and morphologies. Sources will be grouped together if they overlap at the FHWM. Note that this is different from the default island grouping that Aegean does, which is based on pixels within an island. If ``--noregroup`` is set then the island grouping will be based on the (isle,source) id's in the input catalog.
* Fitting will be done on a per island basis, with multiple sources being fit at the same time. The user is able to controll which parameters are allowed to vary at this stage by supplying a number x to ``--priorized x``.
* Fitting will be done on all pixels that are greater than the `--floodclip` limit. If an island has no pixels above this limit then no output source will be generated. Note the special case of `--floodclip -1` which will simply use all pixels within some rectangular region around each input source.
* Output will be written to files as specified by ``--table``.

The parameters that are free/fixed in the fitting process depends on the 'level' of priorized fitting that is requested. Level:

1. Only the flux is allowed to vary. Use this option where you would have otherwise used ``--measure``.
2. Flux and positions are allowed to vary, shape is fixed.
3. Everything is allowed to vary.

In the case that the psf of the input catalogue and the supplied image are different there are three options for describing this difference:
 
1. Use the `--ratio` option, which specifies the ratio of major axes (image psf / catalogue psf). This method works well for small images where the psf doesn't really change over the image, or when the difference is small. 
2. Supply a psf map for the input catalogue using the `--catpsf` option. This will give you ultimate fine control over what the psf of your input catalogue is.
3. Include the psf parameters in the input catalogue as columns `psf_a, psf_b, psf_pa`

Note: If you know how to perform the deconvolve-convolve step for two synthesized beams that are not simply scaled versions of each other, then please let me know so that I can implement this.


### Notes on input tables:
Any [[format|Output-Formats]] that Aegean can write, is an acceptable input format.
The easiest way to create an input table is to modify and existing catalogue.
The following columns are used for priorized fitting:

- Required:  
  - `ra`, `dec`, `peak_flux`, `a`, `b`, `pa`
- Optional: 
  - `psf_a`, `psf_b`, `psf_pa` used for re-scaling the source shapes.
  - `uuid` copied from input to output catalogues
  - `err_ra`, `err_dec` copied from input to output catalogues when positions are not being fit
  - `err_a`, `err_b`, `err_pa` copied from input to output catalogues when shapes are not being fit

Parameters `a`, `b`, `err_a`, `err_b`, `psf_a`, and `psf_b` all have units of arcsec.
Parameters `ra`, `dec`, `pa`,`err_ra`, `err_dec`, and `err_pa` all have units of degrees.