## Introduction
Aegean is a program that is designed to detect and characterize sources within radio images. 

Radio images are very rarely as nice as anything that you'd see on [APOD](http://apod.nasa.gov/apod/astropix.html). They are typically just a bunch of bright blobs with more faint blobs in the background. Case in point is the image in the figure below. There are some obvious bright blobs, most of which look circular, and one of which looks like a slug. The rest of the image just looks like a smoothed stucco pattern.
![VLSS image](http://www.nrao.edu/pr/2004/vlss/vlss1.jpg)

The background rumble that is seen above is due to noise fluctuations in the radio telescope, where as the bright blobs are interesting astrophysical sources - usually galaxies. The galaxies are so distant, and the resolution of radio telescopes is so poor, that even super-massive black-holes at the center of enormous galaxies will just look like a single blob in an image. To learn about the radio galaxies we look at their brightness at a range of different frequencies to build up a sort of radio spectrum. Because we understand how radio emission is produced, we can take a radio spectrum, or even just two or three points on the spectrum, and say something physically interesting about the radio source. The better that we are able to measure the brightness of sources at different frequencies, the better we can understand the radio sources. This is where Aegean comes in.

## What does Aegean do?
Aegean takes an image such as the one above and automates the process of finding and measuring all the sources. It does this in three stages:

1. Characterize the background and noise properties of the image. (see [[BANE|BANE]]).
2. Select all the pixels in the image that are significant deviations from the background, and group all such adjacent pixels into groups. We call these groups islands.
3. For each island - determine how many blobs are required to describe the island, and fit the parameters of each blob.
4. Report the results in a nice format that can be used with other program.

## How do I use Aegean?

