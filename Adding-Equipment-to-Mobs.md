You can add equipment (including equipment from other mods) using: modid:itemname;weight;(optional dimension id).

## 1.12.2

Here's an example 1.12.2 config for More Swords Legacy in the main hand, and Spartan Shields in the off hand:

```
    # These equipped in any dimension (dim specifier left blank)

    S:zombieEquipmentMainhand <
        msmlegacy:draconic_blade;3
        msmlegacy:vampiric_blade;2
        msmlegacy:relic_molten;1
        msmlegacy:wither_bane;2
    >
```

```
    # These items only equipped in the Nether (DIM -1)
  
    S:zombieEquipmentOffhand <
        spartanshields:shield_basic_stone;3;-1
        spartanshields:shield_basic_gold;1;-1
        spartanshields:shield_basic_iron;2;-1
        spartanshields:shield_basic_constantan;1;-1
    >
```

## 1.16.5

…