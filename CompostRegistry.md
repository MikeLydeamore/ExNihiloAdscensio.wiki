#Compost Registry

The compost registry allows items to be composted into any block of your choosing. By default, Ex Nihilo Adscensio only adds items that compost to dirt, but this is not a requirement.

The default items are too numerous to list here.

The format of the JSON is as follows:

```
"modid:item:meta": {
   "value": compostingAmount (float, between 0 and 1),
   "color": {
      "r": red (float, between 0 and 1),
      "g": green (float, between 0 and 1),
      "b": blue (float, between 0 and 1),
      "a": alpha (float, between 0 and 1)
   },
   "compostBlock": {
      "name": "modid:compostblockname",
      "meta": meta
   }
}
```
