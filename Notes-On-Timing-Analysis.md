Eclipsing binary systems (like a neutron star orbiting a regular star) are easy to understand, visualize and analyze.  So we'll start with them.  In the binary system, the neutron star's intense gravity is pulling gas from the surface of the regular star.  As the gas falls towards neutron star it picks up speed, just like a kid jumping off a roof.  By the time gas hits the surface of the neutron star (or the accretion disk around it), it has a huge amount of energy.  On impact, that much of that energy is released as X-rays.  

If a binary system has the right orientation, looking from Earth we see one star go behind the other.  This is an eclipsing system.  The brightness we see (or our telescopes records) varies.  During the eclipse, the source is dimmer and when the system is not in eclipse, it is brighter.  From this change in brightness we can measure the period of the orbit.  From [Kepler's Third Law](http://en.wikipedia.org/wiki/Kepler%27s_laws_of_planetary_motion#Third_law), we can use the period to determine the distance between the stars.  

Our guide to timing analysis (or any other analysis) is the wonderful book [Handbook of X-ray Astronomy](http://www.cambridge.org/us/academic/subjects/astronomy/observational-astronomy-techniques-and-instrumentation/handbook-x-ray-astronomy?format=HB), edited by Arnaud, Smith and Siemiginowska.  Section 5.5 lists the elements needed, the features our tools must provide.  Perhaps the easiest to display a folded lightcurve (aka a pulse phase plot).  Given a period, simply draw the lightcurve modulo the period.  Determining the period is the hard part.  Fortunately, Section 5.5 provides a road map.  First, is a test for periodic signals.  This can be done by binning the data so it should be approximated by a Gaussian curve and then measuring the deviation from Gaussian.  Alternatively, one can use a Kolmogorov-Smirnov test to measure if the events are consistent with a source of constant brightness.  We'll research both options, look at the CIAO code and see if either already has a JavaScript library.  If periodicity is detected, Section 5.5 instructs us to compute a Fourier transform on the events to identify periodic signals.  Then how to create a power spectrum.  

Section 5.5 provides several cautionary notes.  If our telescope didn't evenly sample the lightcurve, we shouldn't use a Fourier transform.  For the eclipsing binary systems we'll look at this shouldn't be an issue.  Some periodic sources have sharp transitions from bright to dim.  This will likely be true for eclipsing binary systems.  For these kind of systems, it is easier to detect the periodic behavior.  For other sources, the transition from bright to dim might be more gradual and harder to see.  

Astronomers occasionally hold "X-ray Astronomy School".  Their notes on timing analysis are [available](http://cxc.harvard.edu/xrayschool/analysis/mnowak_example_II.pdf).  Here's another [good resource](http://cxc.harvard.edu/ciao/workshop/oct08/talks/nowak.pdf).

We need to test our lightcurve code with good X-ray binary sources.  There's a [presentation](http://www-astro.physics.ox.ac.uk/~podsi/lec_c1_4_c.pdf) that has information useful info:

| Source Name     |   Period In Seconds  |
|-----------------|:--------------------:|
|LMC X-4 | 13.5 |
|Vela X-1 | 283 |
|V725 Tau | 104 |

Observation 8242 in Chandra's data archive covers V725 Tau. I'll try to create a folded lightcurve with that event file.

