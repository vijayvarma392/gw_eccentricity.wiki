# Documentation on adding new eccentricity measurement classes.

## Adding a new eccentricity definition
In order to add a new eccentricity measurement method, you need to add a new class definition in the `measureEccentricity` directory.   
Please follow the following conventions
* All new classes should be derived from `eccDefinition` in `eccDefinition.py`, or one of its derived classes (like `eccDefinitionUsingAmplitude`).
* The new class should be named `eccDefinitionUsingMethod` where `Method` is a suitable keyword for your method.
* Once implemented, the new method should be added to the `get_available_methods()` function in the `measureEccentricity.py` wrapper.
* See `notebook/measure_ecc_using_peaks_and_troughs.ipynb` for how to use various different methods.

## Adding a definition based on peaks and troughs in the omega
If your definition is based on using the frequency (omega) at the peaks and troughs, you just need to do the following.
* Override the `find_extrema()` member function to use whichever method you want to use to find the locations of peaks/troughs.

NOTE: This is what **Harald** needs to do to implement his method, and `eccDefinitionUsingFrequencyFits.py` is already set up for him to do this.

## Adding a general definition
If the definition you are using does not depend on the extrema in the omega, then:
* Override the `measure_ecc` member function to use your method of measuring eccentricity.