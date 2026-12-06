# All-Out Assault (markov_chains)

- Date: 2026-12-06. Moxfield last updated **2026-11-23T18:28:31.793Z** (sync exit 0; 100 cards, 90 distinct).
- Edgar Markov · bracket 3 · $40/card cap · Game Changers 2/3.
- Price: **$3.82** (foil $4.66), Scryfall, fetched **2026-12-06 19:12 UTC**. Under the cap. The NO below would hold if the card were free.
- Colour identity BRW (inside Edgar's), Commander legal, not a Game Changer. No official rulings.
- EDHREC: 2,478 of 46,328 Edgar Markov decks (**5.3%**).
- Commander Spellbook: baseline 2 combos, **0** new, 4 near (see Bracket fit).

## Verdict: ADD, cutting Shared Animosity (revised; see Addendum 1. The original verdict was NO)

It's three effects stapled together: an anthem, team deathtouch and a one-shot extra combat. The deck already has the anthem five times over and the alpha-strike turn in Akroma's Will. Team deathtouch is the only new part, and it doesn't fix how this deck loses. The closest cut, Shared Animosity, does the attack job better for 3 mana.

This is closer than Full Throttle (2026-10-23), and the reasons are below.

## The card, verified

> **All-Out Assault** `{2}{R}{W}{B}`: Enchantment
> Creatures you control get +1/+1 and have deathtouch.
> When this enchantment enters, if it's your main phase, there is an additional combat phase after this phase followed by an additional main phase. When you next attack this turn, untap each creature you control.

## Steel-man

It's better than Full Throttle on every axis that review flagged:
- 5 mana, not 6.
- A single `{R}`, not `{R}{R}`. That's 13 reliable red sources (15 that produce R, minus Voldaren Estate's Vampire-only mana and conditional Exotic Orchard).
- It **stays**. After the extra combat it's a permanent +1/+1 to **all** your creatures, not just Vampires, plus permanent team deathtouch. It survives creature wipes, so a rebuilt board comes back bigger.

The extra combat doubles every attack trigger in the 99. From `cards.json`, those are:
- **Sanctum Seeker**: "Whenever a Vampire you control attacks, each opponent loses 1 life". Bloodletter of Aclazotz doubles this on your turn.
- **Carmen**: "Whenever Carmen attacks, return up to one target permanent card…"
- **High-Society Hunter**: attack trigger, sacrifice for a counter.
- **Vampire Gourmand**: attack trigger, sacrifice to draw and be unblockable.
- **Shared Animosity**: applies in both combats.
- **Edgar Markov**: "Whenever Edgar attacks, put a +1/+1 counter on each Vampire you control". This needs Edgar on the battlefield.

Team deathtouch is the part the deck has nowhere else. Today's deathtouch sources are:
- Vault of the Archangel: activated, team-wide, until end of turn, `{2}{W}{B}` each time.
- Sorin's +1: one creature.
- Bloodthirsty Conqueror, Qarsi Revenant and Henrika's back face: only themselves.

Permanent team deathtouch makes every 1/1 token a blocker that trades with anything. That's the **bridge** case: a trade is two deaths, and Blood Artist, Vein Ripper ("Whenever a creature dies") and Cruel Celebrant/Bastion/Grave Pact (your creature dying) all fire. With first strike from Stromkirk Captain ("Other Vampire creatures you control… have first strike") or Edgar, blocking your attackers becomes pure loss for the opponent.

## Why the case fails

**1. Two of its three parts are already in the deck.**
- *Anthem.* There are five static Vampire anthems: Legion Lieutenant, Captivating Vampire, Stromkirk Captain, Edgar Charmed Groom, and Lord of Lineage (Bloodline Keeper's back face). There's also Shared Animosity, plus counters from Cordial Vampire, Indulgent Aristocrat and Edgar's attack trigger. The Mimic, Banner and Door of Destinies reviews each rejected "one more anthem". +1/+1 is additive in the deck's deepest category.
- *Extra combat.* As a once-per-game, one-turn effect, it's the same shape as Akroma's Will ("flying, vigilance, and double strike", and with a commander "lifelink, indestructible, and protection from each color"). Akroma's Will costs one less, is an instant, and gives evasion. All-Out Assault only untaps your creatures, and the opponents' blockers are still there for combat two. Like Full Throttle, it multiplies attack triggers, and the one that scales without Edgar on the battlefield is Sanctum Seeker alone.

**2. Deathtouch is real, but it's aimed at the wrong loss.** Team deathtouch wins board stalls against a few large creatures. The deck's recorded weak spots are board wipes and running out of cards. Every review since the 2026-10-02 shape review has pointed at wipe resilience and card flow. Deathtouch does nothing for either:
- After a wipe, it's a 5-mana enchantment with no creatures to pump.
- Against a go-wide opposing board, deathtouch trades one-for-one. That's what the deck's tokens already do as chump blockers, while Grave Pact and the drain payoffs pay out.
- The deck's dedicated anti-attack card is Ghostly Prison.

**3. It's not a Vampire spell.** No eminence token, Herald's Horn won't discount it, and Voldaren Estate's coloured mana can't pay for it. It's 5 mana with no body. Every other 5-drop in the list is a creature: Anowon, Bloodthirsty Conqueror, Carmen, High-Society Hunter (Olivia's Wrath is the exception, and it's a wipe). Cast with Edgar in the command zone, each of those also brings a 1/1.

**4. Worst case.** In the opening hand it's dead until turn 5, and then it's best cast on a board that already exists. Topdecked on turn 12 with an empty board, it's a blank enchantment. The good draw is the middle one: a board of 4+ creatures that survived to your turn. That's when Akroma's Will or Seeker already closes the game.

**5. Rate against the closest cut.** **Shared Animosity** is the most similar card, a red enchantment that only pumps attackers. Attacking with six Vampires, Animosity gives each one **+5/+0**, while All-Out Assault gives +1/+1. Animosity is 3 mana against 5. Assault wins on toughness, deathtouch and the extra combat, but Animosity is far more damage on the turn the deck is trying to win. Swapping them makes the deck 2 mana slower for a smaller attack. The other attack-push cards (Stromkirk Captain, Akroma's Will) were spared in the Mimic and Full Throttle reviews for first strike and evasion, and those reasons still hold.

## Bracket fit

Not a Game Changer. `combos.py --add` finds **0** new combos. It does find 4 near-combos:
- **Appa, Loyal Sky Bison**: infinite combats (two cards).
- **Carmen + Leonin Relic-Warder** with any of Viscera Seer, Carrion Feeder or Bartolomé: infinite death triggers.

The deck runs neither Appa nor Relic-Warder, so this isn't a veto. But if you ever added Relic-Warder alongside this, it would complete a 4-card infinite using three cards already in the 99. Check that against the "no early infinites" rule first.

## Disagreement check

5.3% of Edgar decks run it. Its homes are extra-combat and attack-trigger commanders: Zurgo, Thunder's Decree 58.1%, Neriv 38.2%, Zurgo Stormrender 34.8%, Kelsien 33.1%. Those decks want a second combat above all. Edgar decks have Akroma's Will and a deep lord package already. The community's low number and this verdict agree, and the independent reason is point 1.

## Cut

None recommended. The only same-role candidate is Shared Animosity, and Assault doesn't beat it (point 5). The 10-30, 11-02, 12-02 and 12-06 (Mimic) reviews found no other cuttable card, and this review doesn't change that.

## Speed premise and what would change it

The verdict leans partly on "it's best when you're already ahead" (point 4). Points 1 and 5 don't depend on game length.

New facts that **would** reopen it:
- **Your losses come from opponents' big creatures out-sizing your board** (board stalls, getting attacked down by a few fat threats), and not from wipes. Then permanent team deathtouch fixes a real loss, and it should be re-run against Shared Animosity on that axis.
- You're already cutting Shared Animosity for another reason, and want the slot to stay an attack enchantment.

## Sources

- `card_facts.py lookup "All-Out Assault" --deck markov_chains --rulings`, 2026-12-06 19:12 UTC.
- `card_facts.py lookup "Akroma's Will" "Sanctum Seeker" "Edgar Markov" "Carmen, Cruel Skymarcher" "High-Society Hunter" "Vampire Gourmand" "Shared Animosity" "Bloodletter of Aclazotz" "Grave Pact" --deck markov_chains`, 2026-12-06 19:12 UTC.
- `edhrec.py card "All-Out Assault" --deck markov_chains`: Edgar Markov 2,478/46,328 (5.3%).
- `combos.py markov_chains --add "All-Out Assault" --near`: baseline 2, 0 new, 4 near.
- Attack-trigger, deathtouch, 5+ MV and red-source counts: scans of `decks/markov_chains/cards.json` after today's sync.

## Addendum 1: deterrence (revised verdict: ADD, cut Shared Animosity)

**The user's point:** team deathtouch deters attacks, even with only a couple of tokens out.

This is a new way of judging the card, and it holds up. The original review treated deathtouch as a **combat trade**, something that matters only after an opponent has already attacked. It never treated deathtouch as **target selection**. In a 4-player pod, an opponent picks who to attack. A board where every untapped 1/1 kills whatever it blocks is the worst target at the table, so the attack goes to someone else. Nothing has to die for that to work, and it works from the turn the enchantment lands.

**I also withdraw one claim.** Point 2 said "every review since the 10-02 shape review has pointed at wipe resilience and card flow." That came from memory, and a grep of the shape review doesn't support it. It is not evidence, and point 2 doesn't stand.

### Re-run on the deterrence axis

**Existing defence against attacks (effect × frequency × duration):**
- **Ghostly Prison**: a {2} tax per attacker, every turn, always on. It deters wide boards, but one large threat pays the tax easily.
- **Vault of the Archangel**: team deathtouch and lifelink until end of turn, `{2}{W}{B}` and a tap per use. You have to hold the mana up through an opponent's turn, which this deck rarely does, and a hidden trick only deters opponents who know about it.
- **Grave Pact**: punishes them after a creature dies. It doesn't stop the attack.

So the deck has nothing that is always on, free once it's down, and visible that stops a few large attackers. Assault covers the gap Ghostly Prison leaves: one or two big threats.

**Why defence matters more here than I credited:** this deck pays a lot of life by design. From `cards.md`:
- Necropotence (pay 1 life per card)
- Black Market Connections (lose 1–3 life a turn)
- three Talismans, Battlefield Forge, Caves of Koilos and Sulfurous Springs (1 damage per coloured tap)
- three shocklands
- War Room (pay 3 life)
- Voldaren Estate (pay 1 life)
- Malakir Rebirth (lose 2) and Anguished Unmaking (lose 3)

Every point of combat damage that goes elsewhere is life the deck can spend on cards and mana.

**Limits, stated honestly:**
- Only **untapped** creatures deter. Anything that attacked on your turn stays tapped through the opponents' turns, which pulls against the aggro plan. The card helps on its cast turn: the trigger *"When you next attack this turn, untap each creature you control"* untaps your team, and you can choose not to attack in the extra combat. That gives you one turn of attacking and still holding up deathtouch blockers.
- It doesn't stop flyers (most tokens can't block them), menace needs two blockers, and trample still gets damage through.
- After a creature wipe, it deters nothing until the board is rebuilt.

### Against the cut, re-scored

The marginal-impact test asks whether a card changes the games you lose.
- **Shared Animosity**: *"Whenever a creature you control attacks, it gets +1/+0 … for each other attacking creature that shares a creature type."* It only scores on a wide swing, which means a board you are already ahead with. It does nothing while you're behind or at parity.
- **All-Out Assault**: does less on the winning turn (+1/+1 against +5/+0 across six attackers). But it works when you're behind or at parity, which is where Animosity is blank. It also gives an extra combat once.

Akroma's Will, the five anthems and Edgar's counters still cover the winning swing without Animosity. Cutting Animosity costs the most redundant part of the deck's deepest category. Adding Assault fills a gap the deck had no always-on card for.

**Cost of the swap:**
- Mana value 3 → 5. The deck's non-land average goes up by about 0.03.
- Red pips stay at 4 (both cards have one `{R}`), and the swap adds one `{W}` and one `{B}`.
- Both are non-Vampire enchantments, so you lose no eminence tokens.
- The combo watch item stands: don't add Leonin Relic-Warder alongside this.

**Runners-up for the cut, and why they stay:**
- Stromkirk Captain: team first strike, which with deathtouch becomes a defensive edge too.
- Captivating Vampire: steals a creature.
- Legion Lieutenant: the cheapest anthem, and it brings an eminence token.

**What would send it back to NO:** your games show you're rarely the player being attacked, or the damage that gets through is mostly flyers and trample. Then deterrence is solving a problem you don't have.

Price is unchanged: $3.82, fetched 2026-12-06 19:12 UTC. The verdict doesn't rest on price.
