NOTE: This functionality doesn't work terribly well, and should not be used. Checkout the [[Priorized Fitting|Priorized-Fitting]] section instead.

The concept of forced measurement is a response to the question "I know there is a source here, you didn't detect it, what is it's flux?". When the option ``--measure --input file.cat`` is specified, Aegean will forego the normal blind source finding and instead just measure the flux of point sources at the positions supplied. 

Aegean will:
* assume all sources are point sources
* cut out a region of the image and choose all pixels within the FHWM of the given location
* calculate the mean flux of the pixels within this region
* calculate the rms of the pixels within this region
* report the input positions (without error), the measured flux and error, and the a/b/pa of the beam (without error)

Ironically this method of measuring fluxes works well for sources that are not detected by Aegean, but is rather bad for sources that can be detected. Typically the flux measured by ``--measure`` will be lower than the same source found in blind source finding. The difference can be from a few percent to a factor of a few.

As mentioned at the top of this page the [[Priorized Fitting|Priorized-Fitting]] option should be used instead.