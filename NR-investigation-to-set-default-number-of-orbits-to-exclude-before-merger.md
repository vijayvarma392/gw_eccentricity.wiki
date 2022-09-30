We provide an option to exclude a certain number of orbits before the merger for locating the pericenters and the apocenters in the data using the argument `num_orbits_to_exclude_before_merger`. 

### Why exclude data before merger?
- The interpolant through the pericenters and apocenters becomes non-monotonic and hence the measured eccentricity becomes non-monotonic and show nonphysical feature very close to the merger.
- For the methods that use envelope fits, the fit has singularity at the merger and there we don't want to use data all the way to the merger. Using data close to merger makes the residual data diverge at the end which might result in non detection of extrema.

### Deciding the default value
To decide the default value for `num_orbits_to_exclude_before_merger`, we look at the measured eccentricity vs time plot using different values of `num_orbits_to_exclude_before_merger` for a set of eccentric NR simulations. The attached pdf shows these results.

[num_orbits.pdf](https://github.com/vijayvarma392/gw_eccentricity/files/9674490/num_orbits.pdf)

`num_orbits_to_exclude_before_merger=1` has the most nonphysical feature in the measured eccentricity. `num_orbits_to_exclude_before_merger=2` removes this nonphysical feature by some amount. As we increase the value `num_orbits_to_exclude_before_merger`, the nonphysical feature goes away. But with increasing `num_orbits_to_exclude_before_merger`, we also lose data in many cases without much improvement. Thus we need to balance these two factors. Looking at the results in the above plots, it seems that `num_orbits_to_exclude_before_merger=2` is the best choice. It improves the measure eccentricity plot in many cases without losing too much data.

### Example plots showing improvements
![ছবি](https://user-images.githubusercontent.com/44096766/193173966-5f0cbac4-baf5-4c49-8efe-26562458642e.png)
![ছবি](https://user-images.githubusercontent.com/44096766/193174079-9760608b-8771-49af-8d63-d6b5722c8d30.png)
![ছবি](https://user-images.githubusercontent.com/44096766/193174345-0f46c002-3f4e-4d74-9468-7936bef6b69a.png)
![ছবি](https://user-images.githubusercontent.com/44096766/193174433-ef41edcc-9f9c-4ac5-8a31-ca24855c4fe7.png)
![ছবি](https://user-images.githubusercontent.com/44096766/193174492-9d7d0730-a9f5-44b4-8fd9-197e16d70dd8.png)
![ছবি](https://user-images.githubusercontent.com/44096766/193174555-ce5dc708-1111-4bff-9944-5edc39e79266.png)


