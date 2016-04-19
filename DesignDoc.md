# Introduction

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
  1. Every hero has a base amount of health. This may vary from hero to hero. The default health for a 

# Numbers

1. The game will use integers for all purposes.
1. The game will not use fractions for any reason, like health, attack, damage dealt, mana cost etc.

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