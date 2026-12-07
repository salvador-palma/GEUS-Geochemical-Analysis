# Geology cheat sheet (for you only, not for the report)

You don't need to know geology. You need to know what each word in Section 5 *means* in one line, and which of *your* data facts it is used to explain.

## The only model you need

- An **element** (Cu, Sr, ...) is what the lab measures, i.e. a column in your data.
- A **mineral** is a crystal made of a fixed set of elements, the way a data record is a fixed set of fields. A rock is a mix of minerals.
- If two elements sit in the same mineral, they go up and down together → **high correlation** → one predicts the other (RQ1).
- If a mineral is spread evenly through a large area, nearby samples are similar → **low nugget** → mappable (RQ2). If it sits in small scattered spots, nearby samples differ → **high nugget** → not mappable.

Every hypothesis in Section 5 is this model applied to one element.

## Words, one line each

| Word | Plain meaning | Explains which data fact |
|---|---|---|
| Goldschmidt groups | An old classification of elements into families by which other elements they like to bond with | Why correlation clusters exist |
| Lithophile | "Likes oxygen": ends up in ordinary rock (silicate) minerals | Sr, Ba, K, Rb, rare earths cluster |
| Chalcophile | "Likes sulphur": ends up in sulphide minerals | Cu pairs with S |
| Siderophile | "Likes iron metal". Mostly went to the Earth's core, so in normal rock it acts like one of the other two | (only in Intro table) |
| Rare earths (REE) | A family of ~15 chemically near-identical elements (La, Ce, Nd, ...) | Correlate at ρ≈0.99, near-perfect baseline |
| Rock-forming mineral | The common minerals most rock is made of (feldspar, quartz, ...) | Smooth in space, follows rock type |
| Ore mineral | A rarer mineral rich in a metal, the thing miners look for | Elements with no strong partner |
| Sulphide | A mineral made of metal + sulphur | Cu/Pb/Zn/Mo/Sb predictable via S and other metals |
| Chalcopyrite / galena / sphalerite | The usual Cu / Pb / Zn sulphide minerals | Same as above |
| Molybdenite | The usual Mo mineral (a sulphide) | Mo |
| Stibnite | The usual Sb mineral (a sulphide) | Sb |
| Scheelite / wolframite | The usual W minerals | W |
| Plagioclase / K-feldspar | Two very common rock-forming minerals. Sr sits in plagioclase, Ba in K-feldspar | Sr and Ba correlate, Sr is smooth |
| Carbonate | Rock-forming minerals like calcite (limestone), can hold Sr | Sr |
| Barite | A barium + sulphate mineral, often in veins | Ba's high nugget |
| Vein | A thin crack in rock, filled with minerals deposited by hot fluids. Centimetres to metres wide | High nugget: a sample on the vein ≠ a sample 50 m away |
| Mineralisation | General word for "ore minerals were deposited here" | Exploration samples |
| Granite intrusion | A large body of molten rock that cooled underground. Can bring W with it over a wide area | W's long range |
| Porphyry system | A large ore system around such an intrusion, with metal spread through a big volume of rock | Mo's lower nugget than Cu/Pb/Zn |
| Mafic | Rock rich in Fe and Mg (dark rock), poorer in Si | Fe–Mg block anticorrelated with Si |
| Nugget (variogram) | Share of the variance between two samples at ~zero distance. High = nearby samples differ a lot | Mappable or not |
| Sill | Total variance the variogram levels off at | Nugget is given as % of it |
| Range | Distance after which samples stop being related | W 35 km, Sb ≥50 km: long range |

## One-line answers for the oral exam

- **Sr**: "Sits in common rock minerals, so it follows rock type. Smooth in space, low nugget, mappable."
- **Cu, Pb, Zn**: "Sit in sulphides, so S and the other metals predict them. But sulphides are in small veins, so nearby samples differ (high nugget) and they can't be mapped."
- **Mo**: "Also a sulphide, few partners, so hard to predict. But it can be spread over bigger volumes, so it's partly mappable."
- **W, Sb**: "Low nugget and long range in this area, so they follow a regional pattern. Few samples, so uncertain."
- **Ba**: "Two hosts: a rock mineral (correlates with Sr) and vein barite (high nugget). Predictable, not mappable."
- **Any follow-up**: "I'm a CS student. These are hypotheses from the literature to explain what the data shows, and the geologist is checking them."

## Sources used in Section 5

- Goldschmidt (1937), already in your bib
- Robb (2005), *Introduction to Ore-Forming Processes*, already in your bib: sulphides, veins, ore minerals of W/Sb/Mo/Cu/Pb/Zn, porphyry systems
- White (2013), *Geochemistry*, Wiley-Blackwell: Goldschmidt groups, rare earths, Sr/Ba in feldspar, mafic rocks
- Isaaks & Srivastava (1989), *An Introduction to Applied Geostatistics*: nugget definition
- Hanor (2000), Rev. Mineral. Geochem. 40:193–275: barite
