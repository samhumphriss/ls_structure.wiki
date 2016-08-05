_The ls_structure project folder has been created by Sam Humphriss under the supervision of Dr Nuala McCullagh, at the University of Durham._

# _**Overview:**_
The code contained is designed to calculate the statistical properties of large scale structure within the universe with the aim of investigating the effect of baryon acoustic oscillation on scales smaller that 100 Mpc (The scale at which BAO is visible).

The code carries out this task in several discrete steps.

The project distorts an initial, uniform particle grid of a given size and resolution by using the Zeldovich approximation for a given input power spectrum.

These final distorted positions are then further subjected to the phenomenon of redshift and formulated into a density grid through the use of a cloud-in-cell algorithm.

This density structure can be used to calculate the output correlation function and power spectrum which then forms the foundations for further statistical study through the use of covariance matrices and similar methods.