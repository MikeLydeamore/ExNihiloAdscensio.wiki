#Sieve Registry

The sieve registry allows blocks to be sifted for drops.

The default items are too numerous to list here.

The format of the JSON is as follows:

```
"modid:item:meta": [
   {
    "drop": {
       "name": "modid:dropname",
       "meta": 0
     },
     "chance": 0.25,
     "meshLevel": 2
    }
 ]
```

Multiple drops go sequentially inside *one* of the modid:item:meta blocks.
