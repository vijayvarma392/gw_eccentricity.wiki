# Investigation using TEOBResumS-Dali
To build a monotonic interpolant through the $\omega_{\text{gw}}$ at the extrema, we build a fit using rational function of the form
$P/Q$, where $P$ and $Q$ are polynomials of order $n$ and $m$, respectively. We find that it is difficult to know what would be the ideal value of $n$ and $m$ apriori as it depends on the specific waveform that is used. Therefore, in the function `get_rational_fit_for_extrema`,
the degrees $n,m$ are set iteratively by choosing the highest values that yields a monotonic fit.

Nevertheless, we want to provide a set of initial values $(n, m)$ which can be adjusted later on to get the best possible values in `get_rational_fit_for_extrema`. We set these initial values in the function `get_approximate_degree_for_rational_fit`.

We want to set these initial values based on the information provided via the waveform only. Thus, we try to get a map between the number of orbital cycles and $(n,m)$. This is obviously not ideal, since the values $(n,m)$ would in principle depend on the initial eccentricity (which we do not know apriori), and other binary parameters like mass ratio and spins. It may also depend on the amount of numerical noise in case of Numerical Relativity waveforms.

Here, try to get a map between the number of orbital cycles and $(n, m)$ using a set of `TEOBResumS-Dali` waveforms with $q=[1,4]$. These are obtained by choosing a waveform and finding the number of orbital cycles within it and then mapping it to the values of ($n,m$) that we get as the final degrees used to build the rational fit using `get_rational_fit_for_extrema`.

<div align="center">
  <img src="https://github.com/user-attachments/assets/c88fed6c-ba9c-4f0f-8352-c80b3ddc9fcd" alt="Alt text" width="400">
  <img src="https://github.com/user-attachments/assets/f69784fd-5707-496c-af75-c7f15a0844c2" alt="Alt text" width="400">
  <img src="https://github.com/user-attachments/assets/5c4d9ac5-b8b9-420f-a3c4-2380c8d1ca10" alt="Alt text" width="400">
</div>

## Summary
| Number of orbits (N) | $(n, m)$ |
|----------|----------|
| $N \leq 20$      | (3,3)  |
| $20 < N \leq 40$ | (4,4)  |
| $40 < N \leq 60$ | (5, 5) |
| $N>60$           | (6, 6) |


