# markov_chains: Caretaker's Talent in for Bastion of Remembrance (NO)

- Moxfield list last updated **2026-12-06T19:27:01.323Z** (sync exit 0, 100 cards, 90 distinct).
- Prices (Scryfall, **2026-12-07 01:31 UTC**): Caretaker's Talent $12.47 (foil $13.42), Bastion of Remembrance $0.32.
- Commander Spellbook: the deck assembles 2 combos, Vito + Bloodthirsty Conqueror and Marauding Blight-Priest + Bloodthirsty Conqueror. Talent adds 0 new and 0 near (re-checked earlier today).
- EDHREC: Bastion has overall rank 324 and sits on the top-commander lists of aristocrats decks (Teysa Karlov 75%, Caesar 78%).

This is the third look at Talent. 11-18 and the 12-07 re-check both said NO. This one asks a new question: does it beat **Bastion specifically**? The case made was "a mediocre 1 drain / 1 gain per death, against guaranteed card draw on a harder-to-remove enchantment every time I play a creature."

## Verified text

- **Caretaker's Talent** L1: "Whenever one or more tokens you control enter, draw a card. This ability triggers only once each turn."
- **Bastion of Remembrance** {2}{B} Enchantment: "When this enchantment enters, create a 1/1 white Human Soldier creature token. Whenever a creature you control dies, each opponent loses 1 life and you gain 1 life."

## Fixing the premise

1. **Talent does not draw "every time I play a creature."** It draws once per turn, on the first turn's tokens. Edgar's eminence makes that easy, but casting three Vampires in a turn still draws one card. The deck's other once-per-turn token draws already fire on that same first token: Idol of Oblivion ("Activate only if you created a token this turn") and Welcoming Vampire ("...once each turn"). Talent adds **+1 card per turn**, and only on turns a token enters.
2. **"Harder to remove" doesn't help it here, because Bastion is also an enchantment.** The resilience argument is real against Idol (artifact) or Welcoming Vampire (creature), but neither of those is the proposed cut. Swapping Bastion for Talent leaves the deck exactly as exposed to removal as before.

## Why Bastion is better than "1 and 1"

Death-drain effects in the 99, grouped by scope:

| Scope | Cards | Type |
|---|---|---|
| Any creature dies | Blood Artist (target player, 1), Vein Ripper (target opponent, 2) | creatures |
| A creature **you control** dies, **each** opponent | Cruel Celebrant, **Bastion of Remembrance** | creature / **enchantment** |
| A token is created or sacrificed | Mirkwood Bats | creature |

- **Bastion is the only death-drain that isn't a creature.** Blood Artist, Vein Ripper, Celebrant and Bats all die to spot removal, to wraths, and to your own sac outlets. Bastion is still in play after a wipe and pays out on the rebuild. Durability is the user's own argument, and here it favours Bastion.
- **The "gain 1" half is a bridge, not filler.** Every death becomes one life gained, and three deck cards turn life gained into more drain:
  - Marauding Blight-Priest: "Whenever you gain life, each opponent loses 1 life."
  - Vito, Thorn of the Dusk Rose: "Whenever you gain life, target opponent loses that much life."
  - Bloodthirsty Conqueror: "Whenever an opponent loses life, you gain that much life."
  
  With Blight-Priest out, each death is 2 drain per opponent, not 1. With Conqueror and either Vito or Blight-Priest out, the first death starts the deck's existing infinite. Bastion isn't required for that loop, but it's one more non-creature, non-tutored way to start it, and that fits the "no tutor-dependent lines" constraint.
- **It serves both modes.** In go-wide mode, chump blocks and trades become drain. In aristocrats mode it's a core payoff. Bastion is a payoff in the line `meta.json` names as the win condition ("convert the board into drain"). Talent is card advantage, and the 11-18 review counted about 13 draw sources already.

## Verdict

**NO.** The swap trades one of two each-opponent death drains, the only one that survives a wipe and a lifegain bridge into both of the deck's loops, for a third copy of "draw one card the turn a token enters." The deck has plenty of draw and fewer drain payoffs, and moving draw up by taking a payoff out goes the wrong way.

- **If Talent were free:** still NO. Price plays no part.
- **What would change it:** if the deck stops being a drain deck (Blight-Priest, Vito and Conqueror leave), or the user reports games stalling with an empty hand while the drain count stays fine. Either way, the cut would be **Idol of Oblivion** (same trigger, less resilient), as the 11-18 review said. Bastion would not be the cut.

## Follow-up: "Then cut Skullclamp instead" (NO)

Skullclamp, verified at 2026-12-07 01:53 UTC ($4.35): `{1}` Equipment. "Equipped creature gets +1/-1. Whenever equipped creature dies, draw two cards. Equip {1}."

The argument has two parts: (a) Talent draws without sacrificing anything, and (b) Skullclamp stops working once a lord is down.

**(b) is half right.** Five permanents give other Vampires +1/+1 or more: Legion Lieutenant, Captivating Vampire, Edgar Charmed Groom, Stromkirk Captain and Lord of Lineage (+2/+2). With any of them out, a 1/1 Vampire token is 2/2, so Skullclamp's -1 toughness no longer kills it. The Coat of Arms and Mimic reviews already noted this. But Skullclamp still draws; it just needs the token to die some other way. The 99 has these free sacrifice outlets: Viscera Seer, Carrion Feeder, Bartolomé del Presidio and Phyrexian Tower. Master of Dark Rites (taps), High-Society Hunter and Vampire Gourmand (on attack) also work, and Baron, Indulgent Aristocrat and Edgar Ancient Bloodlord can do it for mana. Skullclamp needs a sacrifice outlet when a lord is out. It still works.

**(a) counts against Talent in this deck.** Sacrificing the clamped token is where the drain comes from: Blood Artist, Vein Ripper, Cruel Celebrant, Bastion, Mirkwood Bats (token) and Grave Pact all trigger on that death. One sacrifice with Skullclamp draws 2 and drains. Talent's draw triggers none of those.

**The rate isn't close.** Skullclamp draws 2 cards per {1}, as many times a turn as you have mana and bodies, and it's colourless. Talent draws 1 card a turn at most, after 3 mana with a white pip. In the turn after a wipe, Skullclamp is the deck's fastest refill. Talent needs a token to enter before it does anything.

**Verdict: NO.** The lord interaction is real, but the deck answers it with the more than 10 sacrifice outlets it already runs. The cut for Talent, if one is ever wanted, is still Idol of Oblivion.
