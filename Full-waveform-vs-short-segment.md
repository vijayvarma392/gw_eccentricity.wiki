- [Strategy to decrease computation time for long waveforms](#strategy-to-decrease-computation-time-for-long-waveforms)
  * [Reference time](#reference-time)
  * [Reference frequency](#reference-frequency)
- [Computation cost with aligned-spin waveforms](#computation-cost-with-aligned-spin-waveforms)
  * [Computation cost with NR waveform](#computation-cost-with-nr-waveform)
    + [At reference time](#at-reference-time)
    + [At reference frequency](#at-reference-frequency)
  * [Computation cost with SEOBNRv5EHM waveforms](#computation-cost-with-seobnrv5ehm-waveforms)
    + [At the earliest time](#at-the-earliest-time)
    + [At the earliest frequency](#at-the-earliest-frequency)
- [Computation cost for spin-precessing waveforms](#computation-cost-for-spin-precessing-waveforms)
  * [NR waveform](#nr-waveform)
    + [At reference time](#at-reference-time-1)
    + [At reference frequency](#at-reference-frequency-1)
  * [TEOBResumS-Dali waveforms](#teobresums-dali-waveforms)


# Strategy to decrease computation time for long waveforms
For long waveforms, it could be too expensive to measure eccentricity $e_\text{gw}$ at a reference point (time or frequency). This is particularly true for methods such as `AmplitudeFits` which finds the extrema in data one by one making the computation time increase with the increasing number of extrema in the data.

The basic strategy is to use only a small segment of data around the reference point instead of using the full waveform. For reference time, this is straightforward. For reference frequency, we need to do it in a few steps, which we discuss below.

## Reference time
Given a reference time $t_{\text{ref}}$, we can take a given number of orbits $N_{\text{orbs}}$ around $t_{\text{ref}}$. We use the phase $\phi_{\text{gw}}$ to identifiy the relevant segment of the waveform since $\phi_{\text{gw}}$ changes by $\approx 4\pi$ over one orbit.

<div align="center">
<img width="400" height="200" alt="Screenshot 2025-10-30 at 3 30 14 PM" src="https://github.com/user-attachments/assets/6d7611f9-0e6d-4a06-bd5e-7e4a3cfebd5f" />
</div>

## Reference frequency
For measuring $e_{\text{gw}}$ at a reference frequency $f_{\text{ref}}$, selecting the relevant segment requires a map to go from $f_{\text{ref}}$ to the corresponding time $t_{\text{ref}}$ where $e_{\text{gw}}$ is to be measured. The issue is that such a one-to-one map is not available readily because the gravitational wave frequency $\omega_{\text{gw}}$ is not a monotonic function of time.

To get a one-to-one map, the usual method is to build a orbit averaged frequency $\langle \omega_{\text{gw}}\rangle$ from the given waveform frequency $\omega_{\text{gw}}$ by finding the extrema first, see eq. 12 in [2302.11257](https://arxiv.org/pdf/2302.11257). However, it requires us to know the extrema already which we want to do only after we know which segment of the data to use. To avoid this problem, we use  a monotonic fit to the frequency data and use it as a proxy for the orbit averaged frequency. So the steps are:

- First we select a segment of the waveform bounded by the points where $f_{\text{ref}}$ crosses $\omega_{\text{gw}}/2/\pi$ for the first and  the last time.
- If the selected segment has too many samples, we downsample it to save computation time.
- We then fit a power law function inspired by leading order PN behaviour of frequency of quasicircular waveform. See III.C in [2302.11257](https://arxiv.org/pdf/2302.11257). We use `scipy.optimize.least_square` to do this fitting.
We find the fit is very close to actual orbit average frequency.

<div align="center">
<img width="606" height="171" alt="Screenshot 2025-10-30 at 4 00 26 PM" src="https://github.com/user-attachments/assets/35cbec37-ed91-424c-b00b-b359f8c15a0a" />
</div>

- We use the fit in the above step to get the corresponding $t_{\text{ref}}$ using eq. 14 in [2302.11257](https://arxiv.org/pdf/2302.11257).
- Once we have $t_{\text{ref}}$, for the given $f_{\text{ref}}$, we select $N_{\text{orbs}}$ around $t_{\text{ref}}$ using the method described for [reference time](#reference-time).

# Computation cost with aligned-spin waveforms
## Computation cost with NR waveform
We take a long eccentric aligned-spin NR waveform and measure the computation cost and the relative error in eccentricity ($e_{\text{gw}}$) and mean anomaly ($l_{\text{gw}}$) at different reference time and frequency. 
### At reference time
<div align="center">
<img width="400" height="350" alt="Screenshot 2025-10-31 at 10 37 30 AM" src="https://github.com/user-attachments/assets/e069c6c5-e12e-48b7-9d08-503e4f4b4d4f" />
<img width="400" height="350" alt="Screenshot 2025-10-31 at 10 48 18 AM" src="https://github.com/user-attachments/assets/f19f15e8-ee05-4bf1-aad0-8851a30e7f7a" /> <br>

<img width="400" height="350" alt="Screenshot 2025-10-31 at 7 27 55 PM" src="https://github.com/user-attachments/assets/07d74645-272a-4268-ae8b-1c9728640368" />
<img width="400" height="350" alt="Screenshot 2025-10-31 at 7 24 14 PM" src="https://github.com/user-attachments/assets/af05378a-648b-4839-ba73-05f91212aae9" />
</div>

### At reference frequency
<div align="center">
<img width="400" height="350" alt="Screenshot 2025-10-31 at 11 30 49 AM" src="https://github.com/user-attachments/assets/902d2fce-94e7-49dc-9b1a-baaa4ae18c05" />
<img width="400" height="350" alt="Screenshot 2025-10-31 at 11 25 51 AM" src="https://github.com/user-attachments/assets/25a4a67e-cfb1-4337-aa7f-3b1f3ad891c9" /> <br>
<img width="400" height="350" alt="Screenshot 2025-10-31 at 7 35 53 PM" src="https://github.com/user-attachments/assets/029ba5fd-8d7b-420a-bd6e-b6fed1f4b468" />
<img width="400" height="350" alt="Screenshot 2025-10-31 at 7 41 10 PM" src="https://github.com/user-attachments/assets/d12dfbce-39af-41a7-a94e-27f31f91c8ee" />
</div>

## Computation cost with SEOBNRv5EHM waveforms
We compare how the $e_{\text{gw}}$ computation cost varies with the waveform length. For this exercise, we vary the starting frequency for waveform generation and obtain a set of waveforms with different lengths. We then compute the eccentricity at the earliest time/frequency and see how it varies with waveform length. We do this using full vs short segments.
### At the earliest time
$e_{\text{gw}}$ is measured very near the start of the waveform. This plot shows how the computation cost varies with the length of the inspiral. When using the full waveform, the computation cost increases rapidly compared to using only a short segment of the waveform around the reference time. For short waveforms, the gain is small but still better than using full waveform while keeping the relative error $< 10^{-2}$%.

<div align="center">
<img width="400" height="570" alt="Screenshot 2025-11-08 at 10 48 22 AM" src="https://github.com/user-attachments/assets/946c5d2f-a0d3-401b-ae02-973065ca8aa9" />
<img width="400" height="570" alt="Screenshot 2025-11-08 at 10 54 16 AM" src="https://github.com/user-attachments/assets/2b938227-674b-4b1d-a341-fa21cde01bfc" />
</div>

### At the earliest frequency
$e_{\text{gw}}$ is measured at the minimum allowed reference frequency. See [computing at a reference frequency](#reference-frequency) for the steps to perform this using a short segment. This requires more steps compared to computing $e_{\text{gw}}$ at a reference time. We still get similar speedup factor with the relative error $< 10^{-2}$%.

<div align="center">
<img width="400" height="570" alt="Screenshot 2025-11-08 at 11 27 37 AM" src="https://github.com/user-attachments/assets/4ca8293b-8530-49c1-953b-eefb07eba407" />
<img width="400" height="570" alt="Screenshot 2025-11-08 at 11 20 27 AM" src="https://github.com/user-attachments/assets/06ece77b-c2ad-4d5c-a075-4df382adad50" />
</div>

# Computation cost for spin-precessing waveforms
## NR waveform
We take an eccentric spin-precessing waveform and plot the computation time and relative error in eccentricity and mean anomaly. Since this waveform is not very long, it's hard to see how the computation time scales with the reference or frequency, but we get a hint of the relative error.
### At reference time
<div align="center">
<img width="400" height="460" alt="Screenshot 2025-11-06 at 8 29 36 PM" src="https://github.com/user-attachments/assets/bd41c3fe-bd94-4465-95b8-27bf27d6c294" />
<img width="400" height="460" alt="Screenshot 2025-11-06 at 8 36 55 PM" src="https://github.com/user-attachments/assets/fade2eb4-8ab9-45bf-a2dc-2ad6aa49e288" /><br>
<img width="400" height="460" alt="Screenshot 2025-11-06 at 8 48 41 PM" src="https://github.com/user-attachments/assets/d06d9d9b-cc92-4795-ae64-fce258b64837" />
<img width="400" height="460" alt="Screenshot 2025-11-06 at 8 45 06 PM" src="https://github.com/user-attachments/assets/99dc85f9-7fae-4101-8163-fba116c6cf15" />
</div>

### At reference frequency
<div align="center">
<img width="400" height="460" alt="Screenshot 2025-11-06 at 9 28 53 PM" src="https://github.com/user-attachments/assets/f6144b25-3cf9-4b73-aaea-6f174891155f" />
<img width="400" height="460" alt="Screenshot 2025-11-06 at 9 35 49 PM" src="https://github.com/user-attachments/assets/e88a4dd0-4f80-45c8-8936-7b763990158b" />

</div>

## TEOBResumS-Dali waveforms