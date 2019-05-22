### Motivation
From experiments, we know that various medium components, such as glucose, contribute to specific cellular phenotypes ie biomass. In this study, we are interested in modeling the effects of different medium concentrations on relevant metabolic reactions, such as acetylation and methylation. This is relevant for modeling the effects that the nutritional environment has on metabolism in cancer.

### metabolic_sensitivity.m
This is the primary function that performs this analysis. It takes in a genome scale metabolic model, the list of reactions we're interested in, the objective coefficients for the list of reactions were interested in, and an optional scaling argument. The outputs are the metabolic fluxes, reduced costs, shadow prices, and growth rates in excess and depleted medium. 

The pseudocode for this function is as follows:
```
for all 20 reactions:
  for excess and depletion of medium components:
    Set the weight kappa to be 10 for excess and 0.01 for depletion
  for every medium component
    Set the substrate uptake rates to be scaled with respect to kappa for specific components
    Specifically set the substrate uptake rate for methionine to be non-limiting
    First, calculate the growth rate and associated parameters
    Second, calculate the metabolic fluxes for the reaction of interest and associated parameters 
  end
  end
end
```

### Notes:
  * Need to get experimentally validated substrate uptake rates from literature
