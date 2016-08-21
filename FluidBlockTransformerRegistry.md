#Fluid Block Transformer Registry

The Fluid Block Transformer Registry converts a given block into another block when placed into a barrel filled with a specific fluid. By default, Ex Nihilo Adscensio adds the following recipes:

|Block | Fluid | Output | 
|------|--------|-------|
|Dust | Water | Clay |

Each element of the JSON is as follows:

```
{
   "fluidName": "fluidName" (String),
   "input": {
       "name": "modid:block",
       "meta": meta
    },
    "output": {
       "name": "modid:block",
       "meta": meta
    }
} 