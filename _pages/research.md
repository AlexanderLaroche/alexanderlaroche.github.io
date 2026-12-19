---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

I am primarily interested in binary interaction: how the exchange of mass, energy and angular momentum between two stars changes their evolution and final fates. My work combines targeted observations of small samples of binary interaction products with data-driven methods applied to large-scale surveys. A full list of papers can be found on my [publications](/publications/) page.

<figure class="wordcloud">
<img src="/images/research/wordcloud.png" alt="Word cloud of terms from the titles and abstracts of my papers">
<figcaption>Buzzwords from my papers.</figcaption>
</figure>

<div class="project">
<img class="project__img" src="/images/research/he_star_orbits.png" alt="Phase-folded radial velocity curves for five helium stars in binaries">
<div class="project__text" markdown="1">
### Intermediate-mass helium stars in the Magellanic Clouds

[Drout et al. (2023)](https://www.science.org/doi/10.1126/science.ade4970) and [Götberg et al. (2023)](https://ui.adsabs.harvard.edu/abs/2023ApJ...959..125G/abstract) discovered a population of hot, helium-rich stars of 2 to 8 M<sub>⊙</sub> in the Magellanic Clouds, which are thought to have lost their hydrogen envelopes through interaction with a binary companion. Using multi-epoch Magellan/MagE spectroscopy, I measured radial velocities for eight of these stars and found that five are in binaries with orbital periods from 16 hours to 300 days and companions that are invisible in the optical spectra, while three show no binary motion. The binaries are hydrogen-poor and the apparently single stars are nearly hydrogen-free, which suggests that the two groups formed through different evolutionary pathways. I also contributed to the [Stripped-Star Ultraviolet Magellanic Cloud Survey](https://ui.adsabs.harvard.edu/abs/2026ApJ...999...73L/abstract) (SUMS), led by Bethany Ludwig, which identified hundreds of stripped-star candidates from their UV excess.

**Laroche** et al. (2026), [arXiv:2609.30384](https://arxiv.org/abs/2609.30384); Ludwig, Drout, Götberg, Lang & **Laroche** (2026), [ApJ 999, 73](https://ui.adsabs.harvard.edu/abs/2026ApJ...999...73L/abstract)
</div>
</div>

<div class="project">
<img class="project__img" src="/images/research/xp_svae.png" alt="Architecture of the scatter variational auto-encoder: an encoder maps an XP spectrum to a latent space, from which one decoder reconstructs the spectrum and another estimates its scatter">
<div class="project__text" markdown="1">
### Gaia XP spectra and Galactic OB stars

Gaia DR3 provided low-resolution BP/RP (XP) spectra for about 220 million stars, and Gaia DR4, released in December 2026, extends this to about 1.8 billion. With Josh Speagle, I developed a variational auto-encoder that generates XP spectra and their intrinsic scatter without training on stellar labels, and showed with APOGEE giants that the spectra contain [α/M] information. Because the model trains on spectra alone, it can be applied directly to the much larger DR4 sample. Combining DR3 XP spectra with parallaxes and 3D dust maps, I then built XPOB3, a catalog of about one million OB-type stars in the Galactic disk with extinctions, temperatures, masses and ages, roughly sixteen times larger than the largest spectroscopic sample of Galactic OB stars. Helium stars stripped in binaries with masses above 1.6 M<sub>⊙</sub> should be bright enough to enter the catalog, so XPOB3 is the parent sample for a search for stripped stars in the Milky Way, and I plan to extend it to DR4. With Tobias Géron, I have also adapted the autoencoder framework to identify unresolved binaries in photometric surveys, beginning with Rubin observations of 47 Tucanae.

**Laroche**, Speagle & Drout (2026), [arXiv:2612.24882](https://arxiv.org/abs/2612.24882) ([catalog](https://doi.org/10.5281/zenodo.25023736)); **Laroche** & Speagle (2025), [ApJ 979, 5](https://ui.adsabs.harvard.edu/abs/2025ApJ...979....5L/abstract); **Laroche** & Speagle (2023), [ICML ML4Astro workshop](https://arxiv.org/abs/2307.06378); Géron, **Laroche** et al. (2026), [arXiv:2609.05616](https://arxiv.org/abs/2609.05616)
</div>
</div>

<div class="project">
<img class="project__img" src="/images/research/uldm.jpg" alt="Simulated ultra-light dark matter halo density">
<div class="project__text" markdown="1">
### Ultra-light dark matter and strong lensing

With Jo Bovy and Daniel Gilman, I used the flux ratios of eleven quadruply-imaged quasars to constrain ultra-light dark matter (ULDM). ULDM produces wave-interference fluctuations in the host halo density that perturb flux ratios much as dark matter subhalos do, and including them substantially changes the inferred particle mass. Even so, the data disfavor particle masses below 10<sup>−21.5</sup> eV.

**Laroche** et al. (2022), [MNRAS 517, 1867](https://ui.adsabs.harvard.edu/abs/2022MNRAS.517.1867L/abstract)
</div>
</div>

## Talks

<div class="video">
<iframe src="https://www.youtube-nocookie.com/embed/B0eRddAMYsk" title="Radial velocity survey of stars stripped in binaries in the Magellanic Clouds (TASTY talk, University of Toronto)" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

*Radial velocity survey of stars stripped in binaries in the Magellanic Clouds*, TASTY talk, Department of Astronomy & Astrophysics, University of Toronto.
