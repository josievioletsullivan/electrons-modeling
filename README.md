# Don't Lose Sight (of your electrons)

An interactive 3D probability lab for atomic orbitals, built as a probability (CS109-style) project.

Every blue dot is one possible position of an electron, drawn from its quantum probability distribution |ψ|². Drag to rotate, scroll to zoom, and click any dot to see the probability of finding the electron near it.

## What it does

- **One electron (hydrogen):** exact 1s, 2s, 2p_z, 3s and 3d_z² orbitals as 3D point clouds. Clicking a dot gives the probability that the electron is inside a small ball around it, by numerical integration and by Monte Carlo with a 95% confidence interval.
- **Two electrons (helium):** place a detector, assume an electron is found inside it, and see where the other electron is likely to be. The page applies Bayes' rule and reports prior, posterior and lift, so you can test whether the two electrons are independent.
- **Three wavefunctions:** an independent (Hartree–Fock-like) model, a correlated model with a Coulomb hole, and a same-spin model with a Fermi (exchange) hole.
- **Read me tab:** the math behind it — density vs. probability, sampling, Monte Carlo error bars, joint/marginal/conditional densities, Bayes' rule, and why this matters for density functional theory.

## How it works

Everything runs in the browser in a single `index.html` with no build step:

- Dots are sampled by inverse-CDF sampling of the radial distribution plus rejection sampling of the angular part (one electron), and by Metropolis–Hastings MCMC (two-electron posterior).
- Ball probabilities use lattice integration and Monte Carlo; helium marginals use exact radial integrals.
- Equations in the Read me tab are rendered with KaTeX; fonts are Geist from Google Fonts.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server
```

## Notes

Atomic units throughout (lengths in bohr). Hydrogen orbitals are exact; the helium wavefunctions are simple teaching models, not converged helium results.
