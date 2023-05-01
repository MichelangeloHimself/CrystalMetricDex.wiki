![](https://github.com/MichelangeloHimself/Screenshots/blob/main/PKM_CRYSTAL_METRIC_TUT/PokedexPreview.png)

**++++ All of the files required/needed for this implementation can be found here:** [PKMN Crystal Metric Files](https://github.com/MichelangeloHimself/CrystalMetricDex) **++++**

This tutorial is how to change the measurements to Metric as shown in the preview above.

## Contents
1. [Pokedex Formatting](#1-pokedex-formatting)
2. [Updating the Pokedex GFX](#2-updating-the-pokedex-gfx)
3. [Updating the Pokedex Entries](#3-updating-the-pokedex-entries)
4. [Notes/ToDo](#4-notestodo)

## 1. Pokedex Formatting

First we need to change the "lb" on the Pokedex to "kg". To do this we want to open and edit [engine/pokedex/pokedex.asm](https://github.com/pret/pokecrystal/blob/master/engine/pokedex/pokedex.asm). Around **line 1177** make the following changes

```diff
.Number: ; unreferenced
	db $5c, $5d, -1 ; No.
.Height:
-	db "HT  ?", $5e, "??", $5f, -1 ; HT  ?'??"
+	db "HT  ?", $5e, "??", $5f, -1 ; HT  ?m??cm ; METRIC
.Weight:
-	db "WT   ???lb", -1
+	db "WT   ???kg", -1 ; METRIC
.MenuItems:
	db $3b, " PAGE AREA CRY PRNT", -1
```

## 2. Updating the Pokedex GFX

Locate and replace [gfx/pokedex/pokedex.png](https://github.com/pret/pokecrystal/blob/master/gfx/pokedex/pokedex.png) with:

![](https://github.com/MichelangeloHimself/CrystalMetricDex/blob/main/gfx/pokedex/pokedex.png)

And [gfx/pokedex/pokedex_sgb.png](https://github.com/pret/pokecrystal/blob/master/gfx/pokedex/pokedex_sgb.png) with:

![](https://github.com/MichelangeloHimself/CrystalMetricDex/blob/main/gfx/pokedex/pokedex_sgb.png)

## 3. Updating the Pokedex Entries

Copy [mDexConvert.py](https://github.com/MichelangeloHimself/CrystalMetricDex) into your main Pokemon Crystal directory (eg C:\pokecrystal\)
and run mDexConvert.py which will change all of the dex entries in **/data/pokemon/dex_entries** with metric values by referencing the entries found in [PKMN Crystal Metric Files](https://github.com/MichelangeloHimself/CrystalMetricDex).
 
Alternatively you can manually update the dex entries these ones here: [PKMN Crystal Metric Files](https://github.com/MichelangeloHimself/CrystalMetricDex) and replace all of the files in your **data/pokemon/dex_entries/** with the ones you've downloaded.

Here's totodile.asm as example to see what's changed:

```diff
	db "BIG JAW@" ; species name
-	dw 200, 210 ; height, weight
-
+	dw 060, 095 ; height, weight
+	; METRIC
	db   "This rough critter"
	next "chomps at any"
	next "moving object it"

	page "sees. Turning your"
	next "back on it is not"
	next "recommended.@"
```

With all this you should be able to build a rom and have a functional Metric System.

![](https://github.com/MichelangeloHimself/Screenshots/blob/main/PKM_CRYSTAL_METRIC_TUT/MetricPokedex.png)

## 4. Notes/ToDo

- Rewrite some pieces??

- If anything broken/doesn't work or you have a better implementation by all means update it (This is my first tutorial and first time I've ever tried to implement something like this into a pokemon decomp on my own)

- Better Pokedex GFX?

- To "save time" I used the Height & Weight values from Serebii Pokemon GSC Dex Entries which appear to be pretty uniform/rounded off numbers, I think maybe converting the actual values would've given each Pokemon more unique data? (instead of nearly all small pokemon being 30/40cm or 60cm tall for example)
