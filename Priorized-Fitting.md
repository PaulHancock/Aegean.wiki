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

In the case that the psf of the input catalogue and the supplied image are different there are two options for describing this difference. The first is to use the `--ratio` options, which specifies the ratio of major axes (image psf / catalogue psf). This method works well for small images where the psf doesn't really change over the image, or when the difference is small. A better method is to supply a psf map for the input catalogue using the `--catpsf` option. This will give you ultimate fine control over what the psf of your input catalogue is.

If you know how to perform the deconvolve-convolve step for two synthesized beams that are not simply scaled versions of each other, then please let me know so that I can implement this.


### Notes on input tables:
Any [[format|Output-Formats]] that Aegean can write, is an acceptable input format. This includes the 'default' format that is printed to STDOUT. If you created a file using the `--out` option then there are two pieces of advice you should consider:

1. Use an extension such as `.aeg` so that Aegean will not mistake it for another format when using the `--input` command.
2. If you modify the `.aeg` file, keep the first line that starts with `#Aegean` as this is how Aegean determines that this file was created by Aegean.
3. Use the `--table` command instead of `--out` since it will give a more complete description of the data.