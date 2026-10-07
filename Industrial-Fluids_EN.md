# Prosperity Industrial Fluids

> [Home](Home) · [Prosperity Dimension](Prosperity-Dimension_EN) · [Recipes](Recipes_EN) · [中文](Industrial-Fluids_CN)

The six Prosperity fluids feed processing chains rather than direct one-step metal conversion. Distillation, dissolution, centrifuges, chemical baths, and large chemical reactors separate intermediate liquids and cakes into fuels, chemicals, and minerals. Recipes use native GT machine RecipeMaps; search the raw fluid or intermediate material in NEI to find the next stage.

## Choose a product first

| Raw fluid | Main route |
|---|---|
| 浓稠油污 (Thick Grease) | Refining, organic chemistry, desulfurization, and reforming |
| 三途余汽 (Sanzu Residual Steam) | Condensation, distillation, mineral water phase, fungal suspension, and organic products |
| 金属风沙 (metal-bearing grit) | Wet capture and metal cakes; platinum group, rare earths, tantalite, gallium/molybdenum, and indium |
| 至暗泥泞 (dark mire) | Plants, organics, fermented biomass, and fiber |
| 荒原叹息 (wasteland sigh) | Phosphorus, calcium, and trace mineral recovery |
| 枯竭气息 (depleted breath) | Cadmium, alumina, gallium, niobium, and indium-bearing cakes |

Most distillation stages are MV; some high-load stages require HV. Check NEI for voltage, batch sizes, reagents, and output slots, especially 20,000–40,000 L feeds and multi-output recipes. Preserve intermediate liquids and cakes until their downstream routes are understood.

## Refining

Electrothermal cracking, reforming, and related reactions use the **large chemical reactor**; this line does not register oil cracking unit recipes. Electrothermal cracking needs no hydrogen, reforming uses water, and desulfurization still uses hydrogen and produces hydrogen sulfide. Route each fraction to its own recipe and reagents.

## Sanzu: minerals and organic chemistry

Condense Sanzu Residual Steam first. The main tower directly distills 20,000 L of condensate into nine fluid outputs plus ash, including nitrogen, methane, and an organic fraction. The mineral water phase feeds cake recovery. Thermal desorption, chemical baths, sifting, and centrifuging recover cinnabar, redstone, fluorite, phosphorus, and salt; thermal desorption also produces helium.

Culture the organic fraction with fermented biomass and air into **active fungal suspension**. Process it with distilled water, oxygen, and hydrochloric acid, centrifuge the result, then distill the filtrate into seven products:

| Output per filtrate batch | Amount |
|---|---:|
| Phthalic acid | 3,000 L |
| Butanol | 1,500 L |
| Acetic acid | 1,500 L |
| Ethanol | 1,000 L |
| Distilled water | 1,000 L |
| Fulvic acid | 500 L |
| Dilute hydrochloric acid | 250 L |

Phthalic acid is a fluid. Fluorite uses the actual GT++ mineral dust, rather than a nonexistent substitute dust.

## Metal-bearing grit

Wet capture uses distilled water and salt water. Centrifuging separates magnetic, base-metal, refractory, nonmetal, and gallium/molybdenum cakes. Distill the dilute resource liquid into radioactive, tantalite, platinum-group, rare-earth, and nonmetal concentrates. The platinum-group chain uses successive cake formation, chemical washing, and centrifuging, retaining acidic osmium solution at its end.

The gallium/molybdenum branch produces **indium-bearing grit suspension** after acid washing and dissolution. Sifting **10,000 L yields 2 indium dust + 2 silica dust + 6,000 L de-indium grit solution**. Recover boric acid, distilled water, and graphite from that waste-liquid branch.

## Depleted breath and plant byproducts

Chemically wash the depleted-breath indium cake before centrifuging: **10 washed cake → 4 indium dust + 6 native borax dust**. Its current terminal branch no longer produces boric acid; that recovery belongs to the grit waste route.

Dark-mire homogenization uses air and a large chemical reactor. Its organic branch uses fermented biomass and recovers GTNH Raw Bio Fiber with plant-ball byproducts. Expand the wasteland-sigh mineral route according to phosphorus, calcium, and trace-material demand.

## Connect the factory

Store raw liquids, acids, water phases, and waste streams separately. Provide destinations for every output before starting multi-output processing. Universal fluid hubs can connect remote nodes, but each hub locks to one fluid type at a time. Establish one complete chain before expanding acid/water circulation and metal-recovery branches.

> Written for v1.20.98 using the current v1.20.95 industrial ledger and present registration facts. GT L equals Forge mB. Registration checks do not establish sustained machine production or current NEI client acceptance.
