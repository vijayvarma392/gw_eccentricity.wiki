# Long waveform can be expensive to compute $e_{\text{gw}}$
For long waveforms, it could be too expensive to measure eccentricity $e_\text{gw}$ at a reference point (time or frequency). This is particularly true for methods such as `AmplitudeFits` which finds the extrema in data one by one making the computation time increase with the increasing number of extrema in the data.

## Strategy to decrease computation time
The basic strategy is to use only a small segment of data around the reference point instead of using the full waveform. For reference time, this straightforward. For reference frequency, we need to do it in a few steps, which we discuss below.

### Reference time

### Reference frequnecy