# HammerRegistry
The Hammer Registry contains all the recipes created by hammers. By default, Ex Nihilo Adscensio adds the following recipes:  

|Block | Output | Mining Level | Chance | Fortune Chance |
|------|--------|--------------|--------|----------------|
|Cobblestone | Gravel | 0 | 1.0 | 0.0 |
|Gravel | Sand | 0 | 1.0 | 0.0 |
|Sand | Dust | 0 | 1.0 | 0.0 |   

The format of each element in `HammerRegistry.json` has the following format:  
```
"modid:block:meta": [
    {
      "stack": {
        "name": "modid:output:meta",
        "amount": 1,
        "meta": 0
      },
      "miningLevel": 0,
      "chance": 1.0,
      "fortuneChance": 0.0
    }
  ]
```  

This is an **array** of drops, so more drops can be added after the last `]`, remembering to include the comma between entries (but not on the last one!)  

Please note that a malformed JSON may not cause a crash, but may instead cause your custom recipe to not work. Please check the logs carefully.