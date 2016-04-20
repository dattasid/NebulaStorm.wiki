# Introduction

**This is a draft document and contains many errors!**

This is the design document for Nebula Storm, a card game involving playing minions and spells that interact with each other in complex ways.

The game will be a online game running on a server. Users will use a browser based UI ( or other UIs) to connect to the server and play the game. The protocol is currently planned to be http.

# Players

An usual game will be between 2 players. They will usually be 2 clients connected to the game.

# Turn Structure

1. One of the players will be randomly denoted Player 1. Player 1 will get the first turn.
1. The other player will be denoted Player 2, and will be the next turn.
1. The two players will keep alternating turns for the rest of the game.

# Mana 

1. This is a resource based game. Each player spends mana to take every action.
1. Each player has access to N mana at the start of his Nth turn.
  1. This rulemay be overridden by specific game modes.
1. A player cannot spend more mana than he has. If an action costs more mana than he currently has, he cannot take that action.
  1. If a player can afford an action's cost, but further effects of that action (eg triggered effects) will lower his mana below zero, s/he still can take that action.
1. A player can have negative current mana. This is considered equivalent to zero mana. Any effect that queries the amount of mana a player has, will be reported a value of zero.
1. An effect or spell can increase the amount of mana a player has.
  1. There is no upper limit to how much mana a player can have in one turn.
  1. If a player has negative mana, any additional mana will add to that negative number.
  For example, if a player has -1 mana, s/he will need to gain 2 mana to have 1 mana in his/her pool.
  1. Clarification: A player at -1 mana can cast 0 mana cost actions.

# Hero

Each player starts the game with a unit called a Hero. The hero represents the player in the game. When the hero dies, the corresponding player loses the game (detailed rules follow).

The hero has the following attributes: health, hero power.

1. Health
  1. Every hero has a base amount of health. This may vary based which hero it is. The default health for a hero, when no specified otherwise, is 30.
    1. [Under discussion]Specific game modes may modify the base health of heroes, usually be a percentage.
  1. The hero starts teh game with this base amount of health.
  1. The hero loses health when taking damage, can be healed to gain health.
  1. The hero may no be healed to a value more than the base health that he started the game with.
  1. If the hero health goes equal to or below zero, the player loses the game during the next death calculation phase.
  1. If both heroes have less or equal to zero health during a death calculation stage, the game ends in a draw.
1. Hero power
  1. A hero may have one or more spells called hero powers.
  1. A hero may only cast one hero power, once, every turn.
    1. This may get overridden by card effects, each card will specify exactly how.
  1. The hero power spell is put in the graveyard by casting it. It is/They are always available every turn.
  1. Hero powers are not considered spells. Any effects triggered by spells are not triggered by hero powers.
  1. Effects can specifically be triggered by hero powers.
  1. Hero powers need not always be an castable ability. It can also be a passive effect like an enchant.
  1. Suggestions:
    1. Hero powers should be underpowered for the mana cost since they provide a card advantage by using them instead of cards.
	1. Hero powers should cost a low amount of mana so that they can be cast in early game too.
1. Attacking
  1. A hero starts with an attack value of zero (unless superceded by hero design).
  1. A hero cannot fight a minion, or the enemy hero, while his attack value is zero.
  1. A hero can gain temporary attack values via effects and abilities.
  1. If a hero has a attack value, s/he can attack either a minion or the enemy hero once per turn.
    1. How many times a hero can attack per turn can be overridden by effects.
  1. Suggestion: A hero should not start with, or be granted by a spell or ability, a permanent amount of attack value.
1. Deck restrictions
  1. The cards that can be put into a deck are restricted based on the hero chosen.
  1. (Proposal) Each Hero has a race and a class. Some cards can be put in the deck only for a certain hero, some only for a certain race, some only for a certain class etc.

# Cards
1. Every Hero, Minion, Hero power, Spell, Ability and Enchantment must be represented as a card. This includes token enchantments and minions that come into play as an effect and cannot be included in a deck.
  1. The main purpose for making everything a card is for organising.
# Numbers

1. The game will use integers for all purposes.
1. The game will not use fractions for any reason, like health, attack, damage dealt, mana cost etc.
1. If certain calculations would lead to fractions, it will rounded up or down or to the nearest integer, as specified by the context.


Notes include later

A spell may affect other objects than the player declared target of the spell. This is the effect of the spell text. Example: Deal 4 damage to target and 1 damage to all other minions of type X.

<style>
ol {
  list-style-type: none;
  counter-reset: item;
  margin: 0;
  padding: 0;
}

ol > li {
  display: table;
  counter-increment: item;
  margin-bottom: 0.6em;
}

ol > li:before {
  content: counters(item, ".") ". ";
  display: table-cell;
  padding-right: 0.6em;    
}

li ol > li {
  margin: 0;
}

li ol > li:before {
  content: counters(item, ".") " ";
}

</style>