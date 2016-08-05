## _**An overview of the Zeldovich approximation:**_

The Zeldovich approximation is a statistical method attributed to Yakov Borisovich Zel'dovich in 1969. The method is derived from Lagrangian perturbation theory and it provides a way of distorting a particle grid to give a set of statistical properties that approximately matches that of any given input distribution. The method finds extensive use in the area of cosmological N-Body simulation since it can be used alongside the Cosmological principle(?) to run simulations that are more representative of the universe that we are able to observe which further increases our power to test predictive models.

## _**Mathematics:**_
The approximation code first sets out to generate a density field with the correct statistical properties given by the input power spectrum. By taking a uniform, real 3-dimensional field that has been Fourier transformed into k-space the process of generating a density field with a Gaussian distribution becomes a complex calculation. At this stage a Gaussian low-pass filter serves to make the final result more presentable by curtailing the low frequency signal from the input spectrum.

After the generation of a suitable density grid the code generates displacement vector for each particle. The calculation is done in k-space, where the values at (0,0,0) must be explicitly defined since the power spectrum does not contain any data at ordinate 0.

Finally, the uniform particle grid is displaced with an Eulerian integration, using the calculated displacement vectors and a provided redshift parameter for the time interval. The whole displacement is scaled by the cosmological growth function to account for the universal rate of growth over the course of the integration.
