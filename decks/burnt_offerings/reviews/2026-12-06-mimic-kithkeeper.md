# burnt_offerings — Metallic Mimic, Kithkeeper (2026-12-06)

| Card | Verdict |
|---|---|
| **Metallic Mimic** | **NO.** Most of the deck's Elementals enter only to be sacrificed, so the counter is usually wasted. It overlaps Incandescent Soulstoke, it would be a 12th amplifier when the shape review says no new ones, and Ashling and the Incubator can't touch it because it isn't an Elemental while you're casting it. |
| **Kithkeeper** | **NO, but it's the closer call.** Through Ashling it really does make about 6–8 permanent 1/1s for {2}. But its tokens are Kithkin, not Elementals, so they miss the deck's main payoff (Omnath, Locus of Rage). It lands in the deck's deepest role (22 generators), and the only same-role cut, Subterfuge, isn't clearly worse. |

## Inputs

- List synced from Moxfield, last updated **2026-12-06T17:38:48.327Z** (sync exit 0): 100 cards, 37 lands. Urza's Incubator is in and Fellwar Stone is out. Promise of Loyalty, Living Death and Molten Echoes (ADDs from `2026-12-06-nine-card-batch.md`) are **not** in the list yet. Their named cuts (Time Wipe, Primal Beyond, Descendants' Fury) are still in.
- Prices (Scryfall, fetched **2026-12-06 17:40 UTC**): Metallic Mimic **$1.03**; Kithkeeper **$0.09**. Price doesn't affect either verdict. Both would stand if the cards were free.
- EDHREC: Kithkeeper is in **1.1% of Ashling, the Limitless decks (319/29,290)**. Metallic Mimic isn't among Ashling's top commanders or on the commander page at all. Its top homes are typal commanders (Hakbal 52.9%, Magda 65.9%).
- Commander Spellbook (`combos.py --add`): 0 new combos for either, against a deck baseline of 0. Mimic's only near-combo is with Murderous Redcap, which isn't in the deck.

## Verified text

- **Metallic Mimic** {2}, Artifact Creature — Shapeshifter 2/1: "As this creature enters, choose a creature type. This creature is the chosen type in addition to its other types. Each other creature you control of the chosen type enters with an additional +1/+1 counter on it."
- **Kithkeeper** {6}{W}, Creature — Elemental 3/3: "Vivid — When this creature enters, create X 1/1 green and white Kithkin creature tokens, where X is the number of colors among permanents you control. Tap three untapped creatures you control: This creature gets +3/+0 and gains flying until end of turn." Ruling: X is counted as the ability resolves.
- **Ashling, the Limitless**: "Elemental permanent spells you cast from your hand gain evoke {4}… Whenever you sacrifice a nontoken Elemental, create a token that's a copy of it. The token gains haste… sacrifice it unless you pay {W}{U}{B}{R}{G}." Ruling: the token "doesn't copy… whether it had any counters on it."
- **Urza's Incubator**: "Creature spells of the chosen type cost {2} less to cast."
- **Incandescent Soulstoke**: "Other Elemental creatures you control get +1/+1."
- **Omnath, Locus of Rage**: "Whenever Omnath or another Elemental you control dies, Omnath deals 3 damage to any target." Also, landfall: "create a 5/5 red and green Elemental creature token."
- **Belonging** {5}{W}: "create three 1/1 colorless Shapeshifter creature tokens with changeling", plus encore.
- **Subterfuge** {4}{U}: "target creature gains flying and 'Whenever this creature deals combat damage to a player, draw that many cards' until end of turn", plus encore.
- **Springleaf Parade**: "Creature tokens you control have '{T}: Add one mana of any color.'"
- **Vernal Sovereign**: its Elemental token's "power and toughness are each equal to the number of creatures you control."
- **Jubilation**: "creatures you control get +2/+2 and gain trample until end of turn."
- **Blasphemous Act**: "costs {1} less to cast for each creature on the battlefield."
- **Collective Inferno** and **Omni-Changeling**: Convoke.
- **Twinflame Travelers**: "If a triggered ability of another Elemental you control triggers, it triggers an additional time."

## Metallic Mimic: NO

**Best case.** You name Elemental on turn 2. After that, every Elemental you keep is 1 bigger. Omnath, Locus of Rage's landfall 5/5s become 6/6s, the Vernal Sovereign token grows by 1, and Mimic is itself an Elemental, so its own death triggers Omnath, Locus of Rage.

**Attack.**
- **Most Elementals enter to die.** The 12-02 review counted 21 Elementals that are "usually evoked, in the graveyard by end of turn". The counter lands on a creature that's sacrificed straight away. Ashling's token copy gets its own counter as it enters, but the token is gone at your end step unless you pay WUBRG. Counters only stick on hard-cast Elementals and on token makers' Elemental tokens (Omnath Rage, Vernal Sovereign).
- **It overlaps Soulstoke.** Incandescent Soulstoke already gives other Elementals +1/+1, and it does it to creatures already on the battlefield as well. Nothing in the 99 cares about +1/+1 counters as counters. The cards that mention counters (Avenger, Omnath Roil, Jenova) all *place* them, and none of them pays off on them.
- **Ashling's discounts don't apply.** On the stack, Mimic is an Artifact Creature — Shapeshifter. It only becomes an Elemental as it enters, so it gets no Ashling evoke, and the Incubator and Gathering Stone don't reduce it.
- **Shape.** It's an amplifier. Amplifiers are 11 deep, and `2026-12-06-shape.md` set that pillar to "↓ (no new ones)". Mimic's effect is additive (+1 power), and the rubric's closing filter prefers multipliers.
- **Worst case:** you draw it on turn 10 and get a 2/1 for 2.
- **Disagreement check:** the community agrees. It's a typal staple for commanders that cast many creatures of one type that *stay*. In this deck they mostly don't stay, and that's the specific difference.

The verdict doesn't depend on game speed, and it would still be NO if Mimic were free. No counter-proposal: +1 power on Elementals isn't a gap. The open gaps are protection and cost reduction.

## Kithkeeper: NO (close)

**Best case.** This card is better in this deck than its 1.1% suggests.
1. It's an Elemental, so with Ashling you can evoke it for {4}, or **{2} with Urza's Incubator**. (The evoke cost is generic, so Kithkeeper's {W} pip doesn't matter.)
2. With Ashling, you get two vivid triggers: one from the original, and one from Ashling's hasty token copy. X is at least 2 (Ashling is red, and Kithkeeper or its copy is white when the trigger resolves). On a normal mid-game board it's 3–4. That's **about 6–8 permanent 1/1s for {2}**, plus two Elemental deaths (the original and the copy) for Omnath, Locus of Rage. Twinflame Travelers doubles both Ashling's trigger and the vivid triggers. The Greenwarden/Graveshifter loop can bring it back every turn.
3. The tokens connect to at least six verified cards: Springleaf Parade (each token becomes a mana source of any colour), Collective Inferno and Omni-Changeling (convoke), Blasphemous Act (cheaper), Vernal Sovereign's token (bigger), Jubilation (+2/+2 trample on a wide board), and Kithkeeper's own "tap three" ability on the hasty copy.

That's a real case, and it covers both of the deck's modes: combat bodies and fuel for evoke turns (Parade and convoke).

**Attack.**
- **The tokens aren't Elementals.** The deck's main payoffs check for Elementals: Omnath, Locus of Rage's death damage, Soulstoke's +1/+1, and Descendants' Fury's shared type. A Kithkin token that dies in your own Blasphemous Act deals 0 damage. That's what separates Kithkeeper from **Belonging**, which the deck already runs. Belonging's three changeling tokens are every type, so they *are* Elementals and they feed all three of those cards. Belonging also has encore. With Ashling, Belonging makes a guaranteed 6 tokens, and Kithkeeper makes 2X tokens. Kithkeeper only makes more once X reaches 4, and its tokens do less.
- **It's the deepest role.** Generators number 22, and the shape review holds that pillar flat. Other cards in the deck already make bodies: Avenger of Zendikar, Belonging, Vernal Sovereign, Omnath Rage (landfall), Titan of Industry and Springleaf Parade. Kithkeeper is additive in that category. It doesn't fix a thin one.
- **No effect on the losses on record.** The deck's recorded weak point is Ashling dying while protection is still 1 card (`2026-12-06-shape.md`, goldfish checklist). Kithkeeper does nothing there. Without Ashling, it's 7 mana for a 3/3 and about three tokens (5 mana with the Incubator).
- **Its tokens die to your own sweepers.** The deck plays Blasphemous Act and Time Wipe. This is minor, but the token value doesn't survive your own wipe.
- **Speed check:** none of this depends on how fast games end. In a longer game the Greenwarden loop brings it back more times, but the same is true for every other generator.

**Cut, if it came in:** it would have to replace a generator, since the shape keeps the count flat. The fairest same-role comparison is **Subterfuge**. It's the one generator no earlier review has defended as a cut candidate. Head to head:
- Subterfuge through Ashling gives a hasty 3/5 copy. It can give itself or a bigger creature flying and draw cards equal to the damage it deals: 3, or 5+ on Omnath Rage's 5/5 token or a large Vernal token. Its encore is a late-game draw engine.
- Kithkeeper gives about 6–8 bodies that don't feed Omnath Rage.

That's a taste swap between card draw and board width. It's not a clear upgrade, and the cut rules require the outgoing card to be actually worse. Runners-up: Belonging (spared because its tokens are Elementals, see above) and Omni-Changeling (it copies the best Elemental on the battlefield, so it's flexible).

**Disagreement check:** 1.1% inclusion. The deck sees more here than average, because it plays both the Incubator and Springleaf Parade. But it isn't enough to beat Belonging or Subterfuge.

## What would change this

- **If you've decided against Living Death,** its named cut, Primal Beyond, is still in the deck, so that slot is open. Kithkeeper would be a reasonable card to put there (Parade and convoke make the tokens partly a mana card). But Living Death is still the stronger use of the slot (`2026-12-06-nine-card-batch.md`).
- **If you find you lose with nothing on board after your own wipes,** wide permanent tokens become a sub-plan, and Kithkeeper over Subterfuge becomes the right swap.
- **Mimic:** nothing in reach. It would need a list where Elementals stay on the battlefield, and that isn't this deck.
