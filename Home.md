Welcome to the Eccentricity wiki!

## Calls
* [call22-04-21](call22-04-21)
* [call22-03-24](call22-03-24)

## Goals

The overall goal is to come up with a definition of eccentricity that can be used for NR, waveform models, parameter estimation, and astro applications. This repo is for collecting useful scripts and knowledge.

### Short term goals
* [x] Standardize the definition of eccentricity and mean anomaly, at least for aligned-spin eccentric BBHs.
* [x] Should be defined using the waveform.
* [x] Should be suitable for NR, waveform models, PE, and Astro applications.  Should be applicable to as large a subset of existing waveforms/NR codes as possible.
* [x] Should approach Newtonian eccentricity in the suitable limit
* [x] Should be a smooth function of the internal ecc/meanano definitions of NR/WF models.
* [x] Come up with a Python implementation that can be easily used in postprocessing.
* [x] Should be robust (i.e. work with very low failure rate)
### Long term goals
* [x] Should work for small and large eccentricities.
* [x] Should generalize to precessing eccentric binaries.
* [ ] Would be nice if it smoothly connects bound -> unbound cases (for dynamic capture)
* [ ] Have techniques that allow SXS BBH simulations to dial into specific standard-ecc/meanano as part of eccentricity tuning.