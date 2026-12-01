# Jumbo Cactuar: NO

- Deck: lander_commander (Aesi, Tyrant of Gyre Strait), bracket 3
- Moxfield list last updated 2026-11-12T14:12:30.447Z (synced 2026-12-01, exit 0)
- Price: $4.47 (foil $4.68), fetched 2026-12-01 19:06 UTC. Under the $40 cap
- Legal in Commander, colour identity G, not a Game Changer
- Commander Spellbook: 0 new combos (baseline 12). 6 near-misses, none of whose missing pieces (Selvala, Altar of Dementia, Bighorner Rancher, Windswift Slice, Predator's Rapport, Peema Aether-Seer) are in the list or proposed
- EDHREC: overall rank 2777. Its top homes are big-power and combat-damage commanders (Kirri, Talented Sprout 52.8%, 1355/2568; Oviya 38.6%, 1618/4195; Dina 26.2%). It didn't come up in the Aesi data
- Pod premise used: games run turns 9–12 (from the 2026-08-31 audit, not re-asked here). The verdict doesn't rest on speed

## The card (Scryfall, 2026-12-01)

> {5}{G}{G} Creature — Plant, 1/7.
> 10,000 Needles — Whenever this creature attacks, it gets +9999/+0 until end of turn.

There are no official rulings. Note what it does **not** have: trample, evasion or haste. Any creature can chump-block the 10,000 damage. It deals damage to one player and isn't a commander, so there's no commander damage.

## Steel-man

The list already has a one-card enabler that turns it into a kill:

- **Herd Heirloom**: "{T}: Until end of turn, target creature you control with power 4 or greater gains trample". The ability has no sorcery-speed restriction, so you activate it after the attack trigger resolves. Cactuar is 10,000/7 by then, so it passes the "power 4 or greater" check, and the ruling says it keeps trample afterwards. Cactuar plus Heirloom kills whoever you attack.
- **Overwhelming Stampede**: "creatures you control gain trample" until end of turn. You cast it before combat, and the trample stays when the attack trigger resolves. (X is locked when the spell resolves, so Cactuar only adds +1, but the trample is what matters.)
- **Craterhoof Behemoth**: gives your creatures trample when it enters.
- **Swiftfoot Boots**: haste, so it attacks the turn it lands, and hexproof against targeted removal.
- **Finale of Devastation**: finds it with X = 7. **Kodama of the East Tree** and **Turntimber Symbiosis** can put it onto the battlefield (Turntimber's bonus counters don't apply at MV 7).

Without trample it still makes someone chump-block every turn, and a 1/7 body is a sturdy blocker.

## Why it fails

1. **It kills one player per attack, and it takes two cards to do it.** Only three cards in the 99 give trample to another creature (script grep: Herd Heirloom, Overwhelming Stampede, Craterhoof). Two of those already win the game on a normal board without Cactuar's help. So the real package is Cactuar plus one specific 2-drop, and it removes one of three opponents per turn. A 7-mana card that needs a partner and kills a third of the table at a time is weaker than the finishers already in the deck.
2. **Finishers are the deck's most crowded role.** Craterhoof, Overwhelming Stampede, Finale (X ≥ 10), Avenger, Rampaging Baloths, Greensleeves, Scute Swarm, Koma, Verdant Kraken, Cultivator Colossus and Mossborn Hydra are all already in the list (Kalonian Hydra review, recounted against today's cards.md). Seven-drops are especially full: Avenger, Cultivator Colossus, Jin-Gitaxias, Koma, Nezahal, Verdant Kraken and Turntimber Symbiosis, plus Craterhoof and Terastodon at 8.
3. **Without Heirloom it's a 7-mana card that eats one chump blocker a turn.** The deck makes tokens itself, but the pod's go-wide decks have plenty of chump blockers, and each turn one 1/1 token is all it takes. Sorcery-speed destroy effects deal with it the same way they deal with every other fatty.
4. **No land text** (the deck's tiebreaker), and it addresses none of the gaps the audit found: instant-speed interaction, artifact/enchantment answers, sweepers and graveyard hate. The deck has already rejected Kalonian Hydra and Hexhaven Invigorator, and cut Goldvein Hydra and Ghalta, as non-landfall beaters. Cactuar is the same kind of card.

The NO doesn't depend on price; it would still be a NO if the card were free.

## Community check

Its EDHREC homes are commanders that care about power or combat damage, or that hand out trample and evasion (Kirri, Oviya, Dina's sac/drain shells). Aesi lists don't play it, which matches the analysis: this deck lacks the evasion density that makes the card good.

## Counter-proposal

The deck doesn't need another finisher. The same answer applies as in the last two reviews: put the slot toward interaction. The 2026-09-01 audit's candidates (Krosan Grip, Reality Shift, An Offer You Can't Refuse, Aetherize) are still not in the list.

## Cut, for reference only

If you add it anyway: **Zendikar's Roil** (5-mana token engine, the audit's long-standing first cut), then **Jin-Gitaxias, Progress Tyrant** (same MV 7, no land text). Cactuar's case depends on Herd Heirloom, so Heirloom must not be the cut.

## What would change this

- Two or three more ways to give *other* creatures trample or evasion at instant speed (e.g. Rogue's Passage, verified 2026-12-01: "{4}, {T}: Target creature can't be blocked this turn", $0.38). That would make the Heirloom line repeatable rather than a single two-card combination. It would also be a different deck.
- A pod with few creatures, where a 10,000-power attacker rarely meets a blocker. That isn't the pod the audit described (go-wide is one of the threats).
