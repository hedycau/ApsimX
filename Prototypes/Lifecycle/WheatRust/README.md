# Wheat rust LifeCycle prototype (Rust2026V1)

This page explains how the three phases of the wheat rust model in [Rust2026V1.apsimx](Rust2026V1.apsimx) work. The model lives in the `Wheat_rust` simulation under `Field/LifeCycle`. It ports the older [wheatRust2.apsimx](wheatRust2.apsimx), which was built on the retired `LifeStage`/`LifeStageProcess` classes, to the current `LifeCyclePhase` framework. It follows the same patterns as the Alternaria example in [PotatoPests.apsimx](../PotatoPests.apsimx).

All populations are individuals per m² of ground. Every parameter value is a prototype placeholder and needs calibration.

```
            wet day + green leaf                 latent period done (temperature)
  ┌─────────┐ ───────────────────► ┌───────────┐ ──────────────────────────────► ┌─────────┐
  │  Spore  │                      │ Infective │                                 │ Lesion  │ ── dies at end of lifespan
  └─────────┘                      └───────────┘                                 └─────────┘
       ▲                                                                              │  │
       │                       sporulation (Reproduction)                             │  │ reduces Wheat.Leaf LAI
       └──────────────────────────────────────────────────────────────────────────────┘  ▼
  Infestation models (5 June, plus 100/day continuously) also add spores to Spore.
```

## How a LifeCyclePhase works

A `LifeCycle` holds an ordered list of `LifeCyclePhase` children ([LifeCycle.cs](../../../Models/Lifecycle/LifeCycle.cs), [LifeCyclePhase.cs](../../../Models/Lifecycle/LifeCyclePhase.cs)). Each phase holds **cohorts**: groups of individuals that entered the phase on the same day. Each cohort tracks:

- `Population`
- `ChronologicalAge`: days spent in the phase
- `PhysiologicalAge`: progress through the phase, from 0 to 1

Each phase must have four child functions, found by name:

| Child          | Returns                                             | Applied as                                                 |
|----------------|-----------------------------------------------------|------------------------------------------------------------|
| `Development`  | Daily increase in PhysiologicalAge (0–1)            | `PhysAge = min(1, PhysAge + Development)`                  |
| `Mortality`    | **Number** of individuals that die (not a fraction) | `Population -= Mortality`                                  |
| `Reproduction` | Number of progeny produced                          | Sent to the phase named in a `ProgenyDestinationPhase` child |
| `Migration`    | Number of emigrants                                 | Sent to a `MigrantDestinationPhase` (always 0 here)        |

Because `Mortality` must be a count, each mortality function here is `CohortPopulation × MortalityRate`. In that product, `CohortPopulation` is a `VariableReference` to `[<Phase>].CurrentCohort.Population`.

Each day the phase loops over its cohorts. For each cohort, `CurrentCohort` is set so that functions can read that cohort's age and population. Then, in this order:

1. `ChronologicalAge += 1`
2. Development is applied.
3. Mortality is applied.
4. Reproduction and migration are calculated.
5. Progeny are added as new cohorts, with age 0, in the destination phase.
6. Any cohort with `PhysiologicalAge ≥ 1` **graduates**: its whole population moves into one new cohort in the next phase in child order. In the **last** phase (Lesion), graduating individuals die instead.
7. Cohorts with fewer than 0.001 individuals are removed.

Phases are processed in order: Spore, then Infective, then Lesion. So spores that graduate today are processed by Infective on the same day.

### Daily event order

| Clock event           | What happens in this model                                         |
|-----------------------|--------------------------------------------------------------------|
| `StartOfDay`          | `Infestation` models add spores to the Spore phase                 |
| `DoManagement`        | Sowing, fertiliser and harvest scripts run                         |
| `DoPestDiseaseDamage` | Lesions reduce wheat LAI (uses lesion numbers from the previous day) |
| `DoPhenology` … `DoActualPlantGrowth` | Wheat grows                                        |
| `DoLifecycle`         | Spore, Infective and Lesion are processed                          |
| `EndOfDay`            | `RustReport` writes a row                                          |

## Phase 1 – Spore

Urediniospores deposited on the crop canopy.

**Sources.** Spores come from two places:

- `Initial Infestation Spore`: 100 spores on 5 June, arriving with physiological age 0.2.
- `Ongoing Infestation Spore`: 100 spores every day.

Lesion sporulation also adds spores.

**Development** (`Spore/Development/Transfer`):

```
Transfer = LeafWetness × LAISwitch
LeafWetness = 1 if [Weather].Rain ≥ 1.6 mm, else 0
LAISwitch   = 1 if [Wheat].Leaf.LAI > 0.001, else 0
```

The result is either 0 or 1. On a wet day when the crop has green leaf, every Spore cohort reaches physiological age 1 and graduates to Infective. On other days spores wait and die off.

**Mortality** (`Spore/Mortality/MortalityRate`):

```
rate = 1 − (1 − dailyMortRate)(1 − MaxTemp)(1 − MinTemp)(1 − GSinducedMortality)(1 − NoHost)
```

| Factor               | Driver                          | Response                                         |
|----------------------|---------------------------------|--------------------------------------------------|
| `dailyMortRate`      | constant                        | 0.5 /d                                           |
| `MaxTemp`            | `[Weather].MaxT`                | 0 up to 30 °C, rising to 1 at 35 °C              |
| `MinTemp`            | `[Weather].MinT`                | 1 at −2 °C, 0.5 at −1 °C, 0 at 0 °C and above    |
| `GSinducedMortality` | `[Wheat].Phenology.Zadok.Stage` | 0 up to Zadok 89, 0.5 from Zadok 90              |
| `NoHost`             | `[Wheat].Leaf.LAI`              | 1 when LAI ≤ 0, 0 when LAI > 0.001               |

Each factor is an independent daily probability of death, and they combine as `1 − Π(1 − p)`.

Mortality is applied before graduation, so on a wet day the day's mortality is taken first and the survivors graduate.

**Reproduction / Migration:** 0.

## Phase 2 – Infective

Germinated spores that have entered the leaf: latent infections that are not yet sporulating.

**Development** (`Infective/Development`): a linear interpolation on `[Weather].MeanT`.

| MeanT (°C) | 0 | 5 | 15  | 25  | 30 |
|------------|---|---|-----|-----|----|
| rate (/d)  | 0 | 0 | 0.2 | 0.4 | 0  |

This gives a latent period of about 5 days at 15 °C and 2.5 days at 25 °C. There is no development below 5 °C or at 30 °C and above. When physiological age reaches 1, the cohort graduates to Lesion.

**Mortality** (`Infective/Mortality/MortalityRate`):

```
rate = 1 − (1 − LAISwitch)(1 − Establishment)(1 − Moisture9am)(1 − GSinducedMortality)
```

| Factor               | Driver                          | Response                                                                 |
|----------------------|---------------------------------|--------------------------------------------------------------------------|
| `LAISwitch`          | `[Wheat].Leaf.LAI`              | 1 when there is no leaf, otherwise 0                                     |
| `Establishment`      | `EstablishmentSwitch × MortalityDueToResistance` | Resistance mortality, applied only on the first day in the phase |
| `Moisture9am`        | `[Humidity9am]` (estimated 9am RH, %) | 1 below 70 % RH, falling to 0 at 80 % RH and above                 |
| `GSinducedMortality` | Zadok stage                     | 0 below 89.9, 1 from 90                                                  |

How `Establishment` works:

- `EstablishmentSwitch` reads `[Infective].CurrentCohort.ChronologicalAge`. It is 1 when the age is 1 (the cohort's first day in the phase) and 0 afterwards. This reproduces the one-off `EstablishmentMortality` of the old LifeStage model.
- `MortalityDueToResistance` maps `ResistanceRating` to a mortality:

  | ResistanceRating | 0    | 1   | 4    | 12.1 |
  |------------------|------|-----|------|------|
  | mortality        | 0.99 | 0.9 | 0.81 | 0    |

  The default rating is **2**, which kills about 87 % of new infections.

`[Humidity9am]` is a `MinimumFunction` in the Field. It estimates 9am air temperature from MinT and MaxT, works out saturation vapour pressure, and divides `[Weather].VP` by it, capped at 100 % (Eccel, 2012).

**Reproduction / Migration:** 0.

## Phase 3 – Lesion

Sporulating pustules on the leaf. This is the last phase, so lesions that reach physiological age 1 die.

**Development** (`Lesion/Development`): `One / LesionLifespan`, which is 1 / 20 = 0.05 per day. Each lesion lives at most 20 days.

**Mortality** (`Lesion/Mortality/MortalityRate`):

```
rate = 1 − (1 − LAISwitch)(1 − GSinducedMortality)
```

All lesions die when there is no green leaf or when the crop reaches Zadok 90.

**Reproduction (sporulation)** (`Lesion/Reproduction`):

```
spores = CohortPopulation × SporulationRate × AgeFactor × SeverityLimit
```

| Term              | Value or driver                         | Meaning                                                       |
|-------------------|-----------------------------------------|---------------------------------------------------------------|
| `SporulationRate` | 10 spores/lesion/d                      | Spores released per mature lesion per day                     |
| `AgeFactor`       | `[Lesion].CurrentCohort.PhysiologicalAge` | 0 at age 0, rising to 1 at age 0.1 (about 2 days), then 1   |
| `SeverityLimit`   | `[Severity]`                            | 1 − Severity, so release falls as the leaf fills up           |

A `ProgenyDestinationPhase` sends these spores to `LifeCycle` / `Spore`. This closes the loop that drives a polycyclic epidemic.

**Leaf damage** (`Lesion/LesionExpansion`, a `PlantOrganFunctionalDimensionReduction` with host organ `Wheat.Leaf`). At `DoPestDiseaseDamage` each day:

```
ΔLAI = Σ cohorts ( Population × LesionExpansionRate × CmToM2 × LAISwitch )
Wheat.Leaf.LAI −= ΔLAI
```

`LesionExpansionRate` is 0.04 cm²/lesion/d. This is the old `LeafExpansionCon` default; the literature range is 0.01–0.2, and the most susceptible cultivar in Lou and Zeng (1995) was 0.19. `CmToM2` is 0.0001. The reduction is taken **every day** that a lesion is alive, so the leaf area lost builds up over the lesion's life.

**Severity** (`Lesion/Severity`, a helper that the framework does not link):

```
Severity = min(1, Lesion.TotalPopulation × LesionArea × CmToM2 / max(LAI, 0.001))
```

`LesionArea` is 0.02 cm² per lesion (the old `LESA` constant). Severity is the proportion of the current green leaf area covered by living lesions. It feeds `SeverityLimit` and is reported as `LifeCycle.Lesion.Severity`.

**Migration:** 0.

## Outputs

`RustReport` writes one row per day at `EndOfDay`. Its main columns are:

- **Crop and weather:** `Wheat.Leaf.LAI`, Zadok stage, `Weather.Rain`, `Weather.MeanT`, `RH9am`
- **For each phase** (`LifeCycle.<Phase>.…`): `TotalPopulation`, `CohortCount`, `Mortalities`, `Graduates` (Spore and Infective) and `Progeny` (Lesion)
- **Severity:** `LifeCycle.Lesion.Severity`

The `PhasePopulations` and `LAIAndSeverity` graphs in the Field plot the populations of the three phases, and LAI with Severity.

## Current behaviour and calibration notes

With `normal.met` and the default parameters, all three phases fill and sporulation feeds back into Spore. However, lesions peak at only about 10 per m², and Severity stays at about 0. Two settings hold the epidemic back:

- **`Moisture9am`**: every infection dies on any morning below 70 % RH. That is 212 of 366 days in `normal.met`, so few infections survive their 2.5–5 day latent period. This is the main lever. In a test with this mortality set to 0.2, lesions reached about 765 per m² on `normal.met` and about 45,000 per m² in the constant 10–12 °C runs. `DimensionReductionPerIndividual` is capped so a day's leaf loss is at most `MaxDailyLeafLossFraction` (0.5) of live LAI; without the cap, that much lesion expansion drives LAI negative and the wheat model crashes.
- **`ResistanceRating`**: a rating of 2 removes about 87 % of new infections.

Other placeholders to calibrate are `dailyMortRate`, `SporulationRate`, `LesionLifespan`, `LesionArea`, `LesionExpansionRate` and the Infestation numbers.

### Known simplifications

- Spores move to Infective all-or-nothing on a rain threshold. There is no leaf-wetness duration or dew.
- There is no spatial or leaf-layer structure. Lesions are spread over the whole canopy LAI.
- Severity uses lesions alive today, not cumulative necrotic area. Leaf area that lesions have already removed through `LesionExpansion` is no longer counted in LAI.
- Spores that the crop releases are not lost from the field: all progeny go back into the local Spore phase.
