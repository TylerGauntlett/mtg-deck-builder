# Coat of Arms (markov_chains)

- Date: 2026-12-06. Moxfield last updated **2026-11-23T18:28:31.793Z**. That's the same sync as the All-Out Assault review earlier today, and the list hasn't changed since.
- Edgar Markov · bracket 3 · $40/card cap.
- Price: **$18.33**, Scryfall, fetched **2026-12-06 23:19 UTC**. Under the cap. The NO below would hold if the card were free.
- Colourless, Commander legal, not a Game Changer.
- EDHREC: 5,444 of 53,461 Edgar Markov decks (**10.2%**).
- Commander Spellbook: baseline 2, **0** new, **0** near.

## Verdict: NO

It's the strongest anthem the deck could run, but anthems are already the deck's deepest category. It only does a lot once the board is already wide, which means you're already winning. It's symmetric, and today's earlier verdict already spends a 5-mana non-Vampire slot on All-Out Assault.

## The card, verified

> **Coat of Arms** `{5}`: Artifact
> Each creature gets +1/+1 for each other creature on the battlefield that shares at least one creature type with it.

Rulings: it counts creatures, not types. Only one type needs to match, and a creature that shares several types still counts once.

## Steel-man

It's **multiplicative**, unlike Mimic, Door of Destinies or Heraldic Banner. With *n* Vampires, every Vampire gets +(*n*−1)/+(*n*−1). Six Vampires each get +5/+5, which no static lord in the list comes close to. It gives toughness, so the team survives damage-based sweepers. It's colourless, so it fits any mana. And it's always on, unlike Shared Animosity, which only works while attacking.

Almost everything the deck makes shares the Vampire type (from `cards.md`):
- Edgar's eminence tokens, Bloodline Keeper's tokens, Charismatic Conqueror's tokens, Edgar Markov's Coffin's tokens and Elenda's tokens are all Vampires.
- Baron Bertram makes Vampire Rogues.
- Black Market Connections' Shapeshifter has changeling, so it counts as every type.

## Why the case fails

**1. Category depth.** The deck already has these static anthems:
- Legion Lieutenant
- Captivating Vampire
- Stromkirk Captain
- Edgar, Charmed Groom
- Lord of Lineage (Bloodline Keeper's back face)

It also has counters from Cordial Vampire, Indulgent Aristocrat and Edgar's attack trigger, plus Shared Animosity and, if the earlier swap is taken, All-Out Assault. Door of Destinies (08-31) was rejected as "the seventh anthem into a category already six deep". Coat of Arms is a stronger card for the same job, but the job is still filled.

**2. It's only big when you're already ahead.** It scales with board width:
- With 2 creatures, it gives +1/+1.
- With 6, it gives +5/+5.

Wide boards are the turns Akroma's Will and the lords already win. That's the same test the All-Out Assault addendum used, applied consistently. Assault was credited for deterring attacks with **two** tokens out, because deathtouch works regardless of board size. Coat's deterrence needs a wide board first. After a wipe, it's a 5-mana artifact that pumps nothing.

**3. It doesn't feed the drain plan.** The Heraldic Banner review found that none of the drain payoffs read power: Blood Artist, Cruel Celebrant, Bastion, Vein Ripper, Grave Pact and Mirkwood Bats fire the same for a 1/1 or a 6/6. Coat also makes Skullclamp worse. Skullclamp's "+1/-1" no longer kills a pumped 1/1 token right away, so drawing two cards costs you a sac outlet activation. The Mimic review flagged the same issue, but Coat's effect is larger and covers the whole team.

**4. It's symmetric.** It reads *"Each creature"* and *"on the battlefield"*. In a pod that rotates through 10+ decks:
- Any tribal or same-type token deck gets the same scaling.
- The deck's own off-type creatures pair up with opponents' creatures. Bastion's Human Soldier shares a type with any opponent's Humans or Soldiers, and Mirkwood Bats and Carrion Feeder pair with opposing Bats and Zombies.
- The changeling Mercenary gets +1/+1 from every creature on the battlefield, and every one of them gets +1/+1 from it, including your opponents' creatures.

That can help your opponents a lot, and you can't control it.

**5. It costs the same slot as Assault.** It's 5 mana and not a Vampire, so you get no eminence token and no Herald's Horn discount. With All-Out Assault, the deck would have two 5-mana non-creature pump cards. Coat can't take Shared Animosity's slot if Assault already has it. Any other cut means one of the static lords, and all of them are cheaper and bring an Edgar token:
- **Stromkirk Captain** gives first strike, which matters even more alongside Assault's deathtouch.
- **Captivating Vampire** can steal a creature.
- **Legion Lieutenant** costs 2.
- **Charmed Groom** comes back as the Coffin when it dies.

## If you don't take the Assault swap

Then Coat versus Shared Animosity is the real comparison, since both scale with how many creatures share a type:
- Coat is static, gives toughness and is colourless.
- Animosity costs 3, only boosts your own creatures, but only works when attacking.

Coat has the better effect, but it's 2 mana more and symmetric. Points 1–3 still apply: both cards are payoffs for a board that's already winning. That's still NO. Assault won its slot by working when the deck is behind or even, and Coat doesn't.

## Disagreement check

10.2% of Edgar decks run it. That's moderate, roughly twice Assault's 5.3%. The decks that run it usually have fewer cheap lords. This list has five, so the community figure doesn't argue against this verdict.

## What would change it

If you see the deck lose wide-board races, where it's ahead on creatures but can't push damage through and gets out-raced, that's the case for Coat. That would be evidence the closing role is thin. Even then, the first comparison would be against Akroma's Will and the static lords, as an exchange rather than an addition.

## Sources

- `card_facts.py lookup "Coat of Arms" --deck markov_chains --rulings`, 2026-12-06 23:19 UTC.
- `edhrec.py card "Coat of Arms" --deck markov_chains`: Edgar Markov 5,444/53,461 (10.2%).
- `combos.py markov_chains --add "Coat of Arms" --near`: baseline 2, 0 new, 0 near.
- Token and creature types: `decks/markov_chains/cards.md` from today's sync.
