Deckbuilding rules-calls
========================

How a deck pushing a **weapon line** is filled. These are Brandon's calls
(2026-12-15). A deck helper, a matchup report, or decks.get-diced.com's
builder follows them; none of them is an engine rule, so nothing here touches
the Effect IR.

Weapon lines are sets, not keywords
-----------------------------------

Two different things share a word:

- **Keyword effects.** Gimmicks and "with *X* in the name" text match card
  names by case-insensitive substring (see the confirmed rules-calls in
  :doc:`../development/coverage-grind`): "Bladder Punch" is a Ladder card and
  "Stable" contains "Table". A gimmick that wants Fire or Cosmic is a keyword
  effect, not a weapon line.
- **Weapon lines.** A printed set built around one weapon (Ladder, Steel Chain,
  Thumbtack, Baseball Bat, Holiday Wrapping Paper, Saber of Light, …). A player
  pushing a line normally runs all of that line's cards. Membership is the
  ``weapon_line`` list on each card in get-diced's ``cards/cards.yaml``; it is
  never worked out from the name, because cards that merely share the word
  (Pineapple Slam, Sami's Baseball Bat) are not in the set. A card can belong
  to two lines (``weapon_line: [Baseball Bat, Thumbtack]``).

A typical line is a base card at #1, #2 or #3 and one card in each slot three
numbers on from it (#4, #7 … #25 for a #1 base). Some lines add finishes or an
entrance (Saber of Light has its #29 finish and its entrance).

How clean a line's boundary is depends on its age:

- **Newer lines were designed as sets** and their membership is clear:
  Baseball Bat, Holiday Wrapping Paper, Saber of Light, Barbed Wire and
  Thumbtack.
- **Older lines are looser:** Ladder, Kendo Stick, Microphone, Steel Chair,
  Steel Chain and Guitar. Expect more judgment calls about what belongs.

Crowd Meter cards are never part of a line. They set the match or tournament
stipulation, which the player doesn't choose.

Filling a deck
--------------

1. **Fill first.** Put in every card of the line, then take out the ones the
   deck can't run for other reasons (requirements, the stop limit, slot
   clashes).
2. **#13–15 clashes go by skill.** When a line has two cards in one of the
   compare-stop slots, run the one whose compared skill favours the
   competitor: with Agility 10 and Strike 8, the #13 that compares Agility,
   not the one that compares Strike.
3. **Other clashes are the player's choice.** Both cards are still in the set;
   a helper picks the first match and lets the player swap.

Tiers
-----

- **Tier 1:** the line's own cards (``weapon_line``).
- **Tier 2:** any other card with the weapon in its name, Bladder Punch for
  Ladder. A deck wanting Ladder cards would run it when there's room, but it
  ranks below the set: it counts for the line's keyword effects without adding
  synergy of its own.

Whether a card "adds synergy of its own" is read from its text (a card that
looks for the weapon in other cards' names), not from the ``wants_keywords``
field, which is not authoritative (coverage-grind's rules-calls).

.. todo::

   Non-set cards that have the weapon in their name **and** look for it in
   others (Leg Drop Off The Ladder, Steel Chain Punch, Drumstick Choke
   Clutch): tier 1, tier 2, or a tier between? Ask Brandon.
