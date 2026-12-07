# Governments

Each player's government is one 32-bit word at `0x830ED3D8 + 4*player`. The
selected readers compare it with literals; none of them uses a table of
government modifiers. Findings are static unless stated. Addresses are
evidence locators, and the list covers the readers found by a constant scan of
the image, not every possible reader.

| Value | Government |
| ---: | --- |
| 0 | Anarchy |
| 1 | Despotism |
| 2 | Monarchy |
| 3 | Communism |
| 4 | Democracy |
| 5 | Republic |
| 6 | Fundamentalism |

Evidence and limits:
[`government-effects.json`](../../../manifests/government-effects.json).

## Effects by government

`CityUpdate` is `0x82D13978`. `trunc` divides toward zero. A half term is added
once at the stated stage; it is not a final multiplier.

| Government | Effect | Address | Confidence |
| --- | --- | --- | --- |
| Anarchy | Clears four city yield halfwords, `+0x40` to `+0x46` (production at `+0x42`, science at `+0x44`, Gold at `+0x46`), unless cumulative UEA 42 is active. City flag `0x8` at `+0x24` selects the same clearing under any government and overrides UEA 42. Culture at `+0x48` is stored earlier and is not cleared. | `0x82D15314..0x82D1536C` | Strong |
| Anarchy | A city predicate that fits culture-flip eligibility fails for an acting player in Anarchy. | `0x82CF00D8` | Candidate |
| Despotism | The only government that skips subtracting the nuclear count from the per-player level word at `0x830ED4C4`. | `0x82D20E18..0x82D20E34` | Candidate |
| Monarchy | Doubles the [Palace culture term](#palace-culture). | `0x82D150C4..0x82D150DC` | Strong |
| Communism | Production becomes `P + trunc(P/2)`, after the Factory multiplier. | `0x82D14C44..0x82D14C5C` | Strong |
| Communism | Skips all Temple and Cathedral culture, including the indexed Wonder 3 half term. | `0x82D14F24` | Strong |
| Democracy | Science and Gold each become `V + trunc(V/2)`, after building multipliers and UEA 25 and before the indexed Wonder 13 and 16 doublings. | `0x82D14C60..0x82D14C80` | Strong |
| Democracy | Removes the [Palace culture term](#palace-culture). | `0x82D1506C` | Strong |
| Democracy | Three war-declaration paths select a refusal message instead of continuing. | `0x82CCE9F8`, `0x82CD4A8C`, `0x82D2C008` | Strong |
| Democracy | Adopting it stores `turn - 14` to both orders of a pair timestamp at `0x830ED1D8` for each pair with relation 0. | `0x82CDFE1C..0x82CDFE9C` | Candidate |
| Republic | Settlers need population above 1 rather than above 2, and completion removes one population rather than two. Cumulative UEA 45 selects the same path. | `0x82D15A60`, `0x82D15D8C`, `0x82CEC78C` | Strong |
| Fundamentalism | Adds 1 to a nonzero base attack for definitions with none of flag mask `0x8087`, before Wonder and UEA additions. The combat breakdown shows the same term. | `0x82CF2270..0x82CF22A4`, `0x82CD9C6C` | Strong |
| Fundamentalism | Skips the Library and University science multiplier. The UEA 4 Temple addition still applies. | `0x82D14688` | Strong |

No selected branch changes unit support, caravan income, growth or building
cost by government, and no selected Communism branch touches Gold, science or
combat. Readers outside the scan are not excluded.

## Palace culture

The Palace term in `CityUpdate` (`0x82D15060..0x82D150EC`) is:

```text
if city has building bit 0x1
   and government != 4
   and city +0x00 == city +0x01:
    culture += clamp(S, 0, 5) * (2 if government == 2 else 1)
```

`S` is the signed word at `0x830E5AD0 + 128*owner`. The statistics rebuild
`0x82D11AD8` forms it by adding each city's population byte `+0x03`
(`0x82D133F4..0x82D13448`), so it is the owner's total city population and not
a city count. A civilization with total population of five or more therefore
receives 5 culture in its original Palace city, 10 under Monarchy and none
under Democracy. A captured Palace city receives none. These are amounts
before the city-wide culture scaling at `0x82D15174..0x82D152E4` (indexed
Wonder 9 and city flag `0x10` at `+0x3C`), which applies to the whole sum.

The Democracy test is a dedicated comparison with 4 inside the Palace
condition chain. It shares no flag with another government and is separate
from the Anarchy path. The retail government descriptions mention Palace
culture only for Monarchy, and the Palace record's own label gives a fixed
amount. Static evidence does not show whether the rule was intended:
[`palace-culture-government.json`](../../../manifests/palace-culture-government.json).

## Differences from the retail descriptions

- Anarchy is described as stopping culture; the selected clearing block leaves
  city culture and its credit to the owner intact.
- Democracy is not described as losing Palace culture.
- Communism matches its description. The production half is added after the
  Factory multiplier and truncates, so a city producing 1 gains nothing.
- Fundamentalism's attack point applies to the base value before percentage
  modifiers, and only to definitions outside flag mask `0x8087`.

## AI use

- `0x82D13AA0..0x82D13B20` weights a city flag choice by government for
  non-human players: 25, 50, 75, 25, 25 and 100 for values 1 through 6.
- `0x82D1888C..0x82D18908` maps the word at `0x830E5250 + 128*player` (values
  0 to 3) to Communism, Democracy, Democracy and Monarchy and requests the
  change. `0x82CB6E48` holds a second chooser that issues the same command.
- `0x82CBF570` excludes Democracy from its nuclear arm and two later arms. See
  [nuclear actions](nuclear-actions.md).
- `0x82D00C78` adds one to its trade weight under Democracy.

The meaning of the `0x830E5250` word and the availability checks ahead of each
request are not established.
