# *class* **Config_Loader**()
## *function* **__init__** (self)

The initialization function is responsible for loading the related json file with the problem parameters.

## *function* **generate_new_config**(self, ...)

This function generates a json file containing the problem parameters using user inputs.
The json files obey the following formats :
```json
{
    "gamma": float,
    "L": float,
    "n_cell": int,
    "C" : float,
    "rho_inf": float,
    "u_inf": float,
    "P_inf": float,
    "rho_sup": float,
    "u_sup": float,
    "P_sup": float
}

```