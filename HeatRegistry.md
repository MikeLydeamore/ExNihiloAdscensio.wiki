#Heat Registry

The heat registry is used to determine how fast blocks will melt in the crucible. The format is as follows:

```
"modid:blockname:meta": heatLevel
```

The heat level correlates to the amount of fluid produced by a block inside the crucible every 10 ticks (half a second).

By default, Ex Nihilo registers the 16 variants of the following blocks:

|Block | Rate | 
|------|--------|
|Torch | 1 |
|Lava (Flowing) | 2 |
|Lava (Still) | 3 |