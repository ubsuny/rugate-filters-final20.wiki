# Welcome to the rugate-filters-final20 wiki!

This project is to fulfill the requirement of Computational Physics class (PHY505), University at Buffalo (Fall 2020).

# What are Rugate filters?

Rugate filters are usually defined as optical coatings that present a continuous variation of refractive index in the direction perpendicular to the film plane. The rugate filters are used to selectively get specific wavelength ranges of light in reflection. The variation in different refractive index is periodic like sinusoidal waves. In this study, we are only going to look at the reflective index profiles using sine waves.
 
The variation through out the optical thickness of the coating is a sine wave refractive index profile, which is described by:

<img src="https://latex.codecogs.com/svg.latex?n_x&space;=&space;n_a&space;&plus;&space;\frac{n_p}{2}&space;sin(\frac{2\pi&space;n_a&space;x}{P}&space;&plus;&space;\phi)" />

where, 
<img src="https://latex.codecogs.com/png.latex?n_a" /> = average refractive index,

<img src="https://latex.codecogs.com/png.latex?n_p" /> =  peak-to-peak index variation,

<img src="https://latex.codecogs.com/png.latex?\phi" /> = phase angle,

P = period of the sine wave in optical thickness

A remarkable thing about the rugate filters is that the wavelength that we want to be reflected is given by twice the period of the sine wave in optical thickness.
So,

<img src="https://latex.codecogs.com/png.latex?\lambda = 2P"/>

***

# Spectral response of the rugate filters

With the continuous refractive index profile, the spectral response of the rugate filter can be analyzed. There are several analytical approaches to get the reflectance profile for the wavelength spectrum. There are methods like the inverse Fourier transfer method, coupled-wave theory, transfer matrix method, etc. But here we are using the transfer matrix method (TMM) because it is easy to understand and you don't need to have a physics background.

## transfer matrix method for multilayer coating
[[/images/multilayer.png]]

Here we treat the rugate filter as a discrete set of multiple layers. The image above shows how to consider light waves in a multilayer coating. Here, the amplitude of forwarding waves is called 'v', and the amplitude of backwarding waves is called 'w'. The wave entering the first layer has v=1 and w=r (reflected) and the wave going out from the last layer has v=t (transmitted) and w=0. The refractive index is denoted by N and there are n layers.

We now define the phase factor as follows.
[[/images/delta.png]]

Now we can express the waves coming from both sides by the following equation.[[/images/eqs.png]]

In the matrix form, for layer 1 to N-1, it can be represented as,[[/images/mat_eq.png]]

where M is given by,
[[/images/M.png]]

Here we need the reflection and transmission coefficients used in the equation for M. They can be derived from Fresnel's equations for 'p' or 's' polrizations.

[[/images/r_t.png]]

We can use the entering and exiting wave information for the first (N=0) and last (N) layer.
[[/images/M_tilde.png]]

Now we can combine the above equations to find the reflected wave amplitude (r) and transmitted wave amplitude (t) as,
[[/images/final_eq.png]]


The reflected and transmitted power can be given by,
[[/images/T.png]]
[[/images/R.png]]


# References:

1. Bovard, Bertrand G. "Rugate filter theory: an overview." Applied optics 32, no. 28 (1993): 5427-5442.

2. Gunning, William J., Randolph L. Hall, Frank J. Woodberry, William H. Southwell, and Natalie S. Gluck. "Codeposition of continuous composition rugate filters." Applied optics 28, no. 14 (1989): 2945-2948.

3. Byrnes, Steven J. "Multilayer optical calculations." arXiv preprint arXiv:1603.02720 (2016).

4. Johnson, Walter E., and Robert L. Crane. "Introduction to rugate filter technology." In Inhomogeneous and Quasi-Inhomogeneous Optical Coatings, vol. 2046, pp. 88-108. International Society for Optics and Photonics, 1993.

5. Rahmlow Jr, Thomas D., and Jeanne E. Lazo-Wasem. "Rugate and discrete hybrid filter designs." In Optical Thin Films V: New Developments, vol. 3133, pp. 25-35. International Society for Optics and Photonics, 1997.

6. Acquaroli, Leandro N. "Matrix method for thin film optics." arXiv preprint arXiv:1809.07708 (2018).

7. Macleod, H. Angus. Thin-film optical filters. CRC press, 2017.
