# Introduction

**NEMO** is a package devoted to predicting the photophysics of molecules. This means being able to simulate absorption and emission spectra; estimating transition rates for radiative and non-radiative processes; and providing insight into these phenomena. **NEMO** comes from the realization that for properly predicting the behavior of excited molecules, it is necessary to go beyond the paradigm of running single-point excited state calculations on optimized molecular structures. 

To overcome this limitation, **NEMO** resorts to the nuclear ensemble method. Taking an optimized structure at a particular electronic state as starting point and computing its normal modes' frequencies we can generate an ensemble of molecular conformations that correspond to configurations a molecule may attain as a result of vibrations during the lifetime of its electronic state. Running excited state calculations on these various conformations allows us to obtain a fuller picture of the photphysics of a given molecule with vibrational and solvent effects being accounted for. In this way we move towards more accurate simulations that may help shed light on experimental results as well as assisting in materials discovery by exploring the optoelectronic potential of candidate molecules before synthesis.

The theoretical aspects behind **NEMO** can be found in the following papers:


> Leonardo Evaristo de Sousa and Piotr de Silva, Journal of Chemical Theory and Computation 2021 17 (9), 5816-5824 DOI: 10.1021/acs.jctc.1c00476
