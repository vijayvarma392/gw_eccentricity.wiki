This is a place to document how to use/implement different modules and scripts in the package

# Adding new eccentricity definition
Depending on the definition one plans to use, one may use the `eccDefinition` or the `eccDefinitionUsingAmplitude` module as the base and write a derived class

## Adding a definition based on peaks and troughs in the omega
In case your definition is based on using the omega at the peaks and troughs, you should start by writing a derived class using `eccDefinitionUsingAmplitude` as the base.

Use the convention when adding your eccentricity definition. The class should be named `eccDefinitionUsingMethod` where `Method` is a suitable keyword for your method.

* Override the `get_data_for_finding_extrema` function, it should return whatever data you want to use for finding the location of the extrema
* Override the `find_extrema` function if necessary

## Adding a general definition
If the definition you are using does not depend on the extrema in the omega, then your derived class should be based on the `eccDefinition` class and override the `measure_ecc` function.

## Adding a new method to measureEccentricity
Once you implement a definition, it should be added to the `measureEccentricity` wrapper. Include the method in the `get_available_methods`