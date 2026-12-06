# 06 — Surveying and sampling

## Plain-language explanation

Surveying is a two-stage loop:

1. **Survey:** choose a currently available resource, scan a grid around the character, and get density readings plus a waypoint to the strongest point in that grid.
2. **Sample:** travel to a promising area, kneel, and attempt to collect a sample. The result depends on density, surveying skill, random chance, and optional bonuses.

The tool does not create a resource or change its crafting stats. It locates and samples an already existing spawn.

## Tool categories and range

`SurveyTool` stores tool type, survey type, animation, range, and number of grid points. The tool's `type` is loaded from its template.

`SurveyToolImplementation::getSkillBasedRange()` gates range by the player's `surveying` skill:

| Surveying skill | Maximum range |
|---:|---:|
| 20 | 64 m |
| 35 | 128 m |
| 55 | 192 m |
| 75 | 256 m |
| 100 | 320 m |
| 120 | 384 m |

The grid size changes with range:
- below 128 m: 3 × 3;
- 128–255 m: 4 × 4;
- 256 m and above: 5 × 5.

The radial menu can expose tool range settings based on skill.

## Survey list

When the player uses the survey tool, the tool:
1. verifies the player has the survey ability;
2. creates or reuses a `SurveySession`;
3. registers the open tool;
4. asks `ResourceManager` for the resource list matching the tool category.

The spawner reads the player's current planet map and adds active matching resources to the client list. It sorts the matching map by expiration timestamp before sending the resource list. The inorganic tool has a special allowance for resources whose class is inorganic.

## Survey action

`SurveySession::startSurvey()` checks that the player:
- is not inside a structure;
- is not swimming;
- is in a valid posture or mount state;
- has enough mind pool;
- has a valid resource spawn;
- is using the correct tool category.

The manager then calculates the survey grid and density values. Surveying consumes mind based on Focus:

`mindCost = 100 - (Focus / 15)`

The highest density point is used for a resource waypoint when the maximum sampled density is at least 0.1.

## Sampling action

Sampling checks:
- active survey session and tool;
- resource exists;
- player is not in combat;
- player is not inside a structure;
- player is not swimming or in a prohibited mount state;
- player has enough action pool;
- tool category matches;
- radioactive sampling permission is granted when needed.

The character is put into a crouched/kneeling posture. A delayed sampling task runs; posture changes can cancel sampling.

Sampling consumes action based on Quickness:

`actionCost = 124 - (Quickness / 12.5)`

## Density and skill thresholds

In `sendSampleResults()`:
- density below 0.10 fails;
- the density percentage must also meet a skill-dependent threshold: `32 - ((surveySkill / 20) * 6)`;
- a sample-rate calculation combines surveying skill, density, a random 0–100 component, and private-specialization sample-rate bonus.

The sample may fail if the session's gamble condition is not active, there is no rich-sample location, and the calculated sample rate is below 40.

## Sample quantity

The initial maximum is calculated as:

`maxUnitsExtracted = density * (25 + random(3))`

The extracted amount then scales with:
- surveying skill / 100;
- `samplingMultiplier`;
- city private-specialization sample-size bonus.

The current code also supports two temporary bonus paths:
- **Gamble minigame:** success can multiply units by five; failure does not.
- **Rich sample location:** being within 10 meters can multiply units by five.

The code uses an XP cap of 40 normally and 50 for either bonus path.

If the final quantity is less than two units, the player receives a trace-amount result and no normal resource delivery.

## Radioactive samples

The tool may require a confirmation warning for radioactive material. If the sampled spawn is radioactive, the result can apply wounds to health, action, and mind based on sample rate.

## Delayed tasks and cancellation

`SurveySession` holds separate survey, sample, and sample-results tasks. `SampleTask` calls `reSample()` after its delay. The resource manager observes posture changes; when sampling is pending, a posture change stops sampling and cancels pending sample results.

## Practical player workflow

1. Equip a survey tool for the target family.
2. Use the tool and select a resource spawn.
3. Survey the current area.
4. Follow the waypoint to the strongest sampled coordinate.
5. Survey again if necessary to refine the search.
6. Sample at a sufficiently dense location.
7. Repeat until the desired material quantity is collected or the spawn expires.

## Limits of this reconstruction

The source includes specialized minigame and rich-sample mechanics, but this document focuses on the main path. It does not reproduce every UI string, animation packet, or callback detail. The resource density and sample algorithms are described as implemented in the inspected Core3 code, not asserted as a perfect byte-for-byte reproduction of the original SOE client/server behavior.
