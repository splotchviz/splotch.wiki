# What Can I Do with Splotch?

Splotch has been successfully deployed in several astrophysical areas so far for the production of high-quality images, animations and 3D movies. E.g. for galaxy clusters simulations, large scale structure of the universe visualisations, comparisons of modified gravity models and 3D modelling and visualisation of galaxies from real-world observations. The strength of Splotch is support for very large unstructured datasets, producing rich and high-resolution imagery utilising heterogeneous hardware. A few flagship applications showcasing Splotch outcomes are shown below.
<br><br>
## GigaERIS

The GigaERIS simulation [[Tamfal et al]](https://ui.adsabs.harvard.edu/abs/2021arXiv210611981T/abstract) is a high resolution cosmological N-body hydrodynamical 'zoom-in' simulation of the formation of a Milky-Way sized galaxy, featuring over a billion particles in the refined region. The presented video shows the evolution of gas and stars totalling just over half of this volume or ~550 million particles; the remaining particles are dark matter and not shown here. The evolution shown takes place over roughly 1 billion simulated years and is generated offline from over 100 simulation snapshots with a simple linear interpolation. The visualisation is coloured by the density of the particles. 

### Outcomes

<img src="https://user-images.githubusercontent.com/36240171/152992844-59e3d05e-bf72-4fa6-a46c-8daba685f83c.png" width="425"/> <img src="https://user-images.githubusercontent.com/36240171/152992806-527f8252-bb51-425d-919f-2eb7354d5427.png" width="425"/> 

The visualisation was produced by Tim Dykes in collaboration with Lucio Mayer of the Institute for Computational Science at the University of Zurich, utilising HPC resources provided by Cray UK. 

<br><br>
## Klaus Simulation

Description of Dataset:
An N-body-SPH simulation performed using Gadget [REF] was used for the
tests presented here. The simulation is based on about 400 million
particles consisting of 200 million dark matter particles, 200 million baryonic
matter particles (hereafter referred to as gas) and around 10 million star par-
ticles. Particles possess a number of physical quantities, e.g. vectors capturing
spatial coordinates and velocities, or scalars representing smoothing length. Ad-
ditionally gas particles are associated with temperature and mass density. Also,
spectral type and age are properties of star particles. Such quantities can be ex-
ploited in highly-detailed renderings, e.g. by modulating colors and intensities
appropriately.

Splotch Parameters
--> A few lines describing the setting of Splotch parameters for visualisation

### Outcomes

<img src="https://user-images.githubusercontent.com/36240171/152992815-35e9f56c-efaf-476f-9f3c-303bafd42256.png" width="425"/> <img src="https://user-images.githubusercontent.com/36240171/152992821-9cf8452f-2ba2-425c-8912-fc50b63626a7.png" width="425"/> 

Rivi, M., Gheller, C., Dykes, T., Krokos, M., and Dolag, K., “GPU accelerated particle visualization with Splotch”, Astronomy and Computing, vol. 5, pp. 9–18, 2014. doi:10.1016/j.ascom.2014.03.001.

<br><br>
## M83 Visualisation

The M83 dataset is a 3d reconstruction of the nearby spiral galaxy M83, generated through a reconstruction and modelling technique based on the combination of observational images and kinematic modelling [[Dykes et al]](https://doi.org/10.1016/j.ascom.2021.100448). The Splotch software was used both for the reconstruction of the physical model, and for the visualisation of the results - full details may be found in the cited paper. 

In this visualisation, five particle species are rendered, corresponding to the optical stellar distribution, UV stellar distribution, diffuse hydrogen gas, and galactic bulge. The stellar distributions are treated as coloured emissive sources with the colour chosen to correspond to existing composite colour images of the M83 galaxy. The diffuse hydrogen gas is also treated as an emissive coloured source in a cool blue palette. The bulge and dust are treated as white emissive and grey absorptive sources respectively.

### Outcomes

<img src="https://user-images.githubusercontent.com/36240171/152992826-1854afe6-8372-4682-a1b7-e45759b7aa49.png" width="425"/> <img src="https://user-images.githubusercontent.com/36240171/152992827-62d33ea1-3f01-4a20-a919-668ea874bc5c.png" width="425"/> 

The visualisations were produced through a collaboration including Tim Dykes (HPE), Claudio Gheller (INAF-IRA), Baerbel Koribalski (ATNF-CSIRO), Klaus Dolag (MPA Garching), and Mel Krokos (University of Portsmouth).

<br><br>
## PKDGRAV3 Lightcone

The dataset is an extract of the inner sphere (0 < z < 0.08) of a lightcone generated from the seminal PKDGRAV3 2 trillion particle cosmological simulation [[Potter et al.]](https://comp-astrophys-cosmol.springeropen.com/articles/10.1186/s40668-017-0021-1). A single particle species is considered in this visualisation, with a colour assigned as the magnitude of the velocity. 

Outcomes
--> A few images and video of the visualisation


This video was produced by Tim Dykes (HPE) in collaboration with Doug Potter and Joachim Stadel (ICS-UZH).


