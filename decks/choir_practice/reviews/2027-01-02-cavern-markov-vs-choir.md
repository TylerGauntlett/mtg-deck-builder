# Cavern of Souls: markov_chains or choir_practice? (2027-01-02)

**Verdict: choir_practice, cutting Radiant Fountain (ADD). NO for markov_chains.** Same result as 2026-12-26, but one of that review's reasons was wrong (see "Correction").

**STALE SYNC.** Moxfield returned HTTP 403 for both decks. Last syncs (Moxfield updated): markov_chains 2026-12-07T04:41:38.987Z, choir_practice 2026-11-16T22:56:16.937Z. Counts are adjusted to the lists the owner pasted (markov confirmed 12-31, choir 12-22). **Confirm Radiant Fountain is still in the deck.**

## Verified text (Scryfall, 2027-01-02 05:28 UTC)

> **Cavern of Souls**: As this land enters, choose a creature type. {T}: Add {C}. {T}: Add one mana of any color. Spend this mana only to cast a creature spell of the chosen type, and that spell can't be countered.

> **Radiant Fountain**: When this land enters, you gain 2 life. {T}: Add {C}.

> **Voldaren Estate**: {T}: Add {C}. {T}, Pay 1 life: Add one mana of any color. Spend this mana only to cast a Vampire spell. {5}, {T}: Create a Blood token. This ability costs {1} less to activate for each Vampire you control.

Legal in both, not a Game Changer, 0 new combos in either deck (Commander Spellbook).

## Side by side

| | choir_practice | markov_chains |
|---|---|---|
| Creatures of the type | 24 Angels | 33 Vampires |
| Average mana value | 4.5 | 3.3 |
| Mana value 5+ | 11 | 8 |
| If one is countered | nothing is left | eminence ("whenever you **cast** another Vampire spell") still makes a 1/1 |
| Best cut | Radiant Fountain | Voldaren Estate, or Vault of the Archangel / War Room |
| What the cut costs | 2 life, once | Estate: Blood tokens. Vault: team deathtouch and lifelink. War Room: repeatable draw |

## Mana simulation

Chance of having the right colours on curve (turn = mana value), given enough lands. Lands only: no rocks, no Giada mana, no tapped-land delay, no mulligans. 12,000 samples per turn.

| Swap | Creatures of the type | Other spells |
|---|---|---|
| choir: as is | 99.8% | 99.5% |
| choir: Fountain -> Cavern | 99.9% | 99.5% |
| choir: Plains -> Cavern | 99.8% | 99.3% |
| markov: as is | 92.9% | 92.1% |
| markov: Estate -> Cavern | 92.9% | 92.1% |
| markov: Vault -> Cavern | 94.2% | 92.1% |
| markov: War Room -> Cavern | 94.3% | 92.1% |
| markov: Swamp -> Cavern | 93.5% | 91.5% (Necropotence 64% -> 60%) |

## Correction to 2026-12-26

That review counted "turns a colourless land into a white source for 24 Angels" as a main gain in choir_practice. It is worth about 0.1 points: the deck already casts its Angels on colour. **Colour is a reason for markov, not choir.** It does not change the result, because:

- Markov only gains it by giving up Vault or War Room. Against Estate the gain is zero.
- Secluded Courtyard gives Vampires the same colours. The only thing unique to Cavern is the uncounterable clause.

## Why choir_practice

1. The clause protects more there. Angels cost more, and a countered one leaves nothing. Best targets: Avacyn, Sephara, Herald of Eternal Dawn, Archangel of Thune.
2. The cut is nearly free.

**Why not markov_chains:** eminence softens every counter, and its key noncreature spells (Necropotence, Grave Pact, Akroma's Will) get neither the colour nor the protection.

## Limits

- Against a table with no counterspells, this swap is close to nothing. The pod's use of counterspells is not recorded.
- In choir it does not protect Elesh Norn (Phyrexian), Kindred Judgment or Farewell.
- It takes the slot Arcane Lighthouse (12-19) and Secret Tunnel (12-22) were aimed at. Because the colour gain is negligible, this is closer than 12-26 said: if hexproof or shroud creatures cause more trouble than counterspells, Lighthouse is the better use of the slot.

## Community and price

EDHREC card page, 2027-01-02: Edgar Markov 33.9% (18,570/54,823), Giada 28.5% (12,023/42,161). Popularity leans slightly to Edgar; a three-colour deck has more use for the fixing, but this list already has Estate and Path of Ancestry.

Cavern $47.71, Radiant Fountain $2.15, Secluded Courtyard $0.36 (Scryfall, 2027-01-02 05:28 UTC). Cavern is already owned, so the $40 cap was not applied. Price played no part in the verdict.

## What would change this

Radiant Fountain already being gone, which would leave choir_practice without a free cut. Do not cut a Plains for it: that slightly hurts the noncreature spells for no gain.
