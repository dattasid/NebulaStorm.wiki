# Introduction

**This is a draft document and contains many errors!**

This is the design document for Nebula Storm, a card game involving playing minions and spells that interact with each other in complex ways.

The game will be a online game running on a server. Users will use a browser based UI ( or other UIs) to connect to the server and play the game. The protocol is currently planned to be http.

1. The game fast format.
  1. The players take turns making moves.
  1. Only the player whose turn it is is allowed to take actions.
    1. This allows faster turns.
  1. Each player gets a certain amount of time to take all of his actions every turn.
  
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
  1. A hero starts with an attack value of zero (unless superceded by hero design).( See [Fight](# Fight)  )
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
  1. The main purpose for making everything a card is for organizing.

# Fight
1. Only the player whose turn it is can initiate fight action.
1. A spell may force a fight between two minions.
1. A fight always always involves exactly 2 minions.
1. A player can only initiate a fight between one of his minions, with one of his enemy's minions.
  1. This may be subject to additional rules. See Defender.
1. Fights have the following steps.
  1. PREPARE_FIGHT: At this stage, Attacker and defender has been declared. At triggers that target PREPARE_FIGHT are queued in order of play.
    1. The cards that target PREPARE_FIGHT should use the wording in their card text: "Whenever a creature _would_ fight"
    1. Or "Whenever a creature _would_ attack"
    1. Or "Whenever a creature _would_ be attacked"
    1. The triggers can choose to change the attacker, defender, or their modify stats/enchantments.
  1. A Cleanup step happens here. Dead creatures are removed as part of that step.
  1. If either the attacker or the defender is no longer on the field, the fight event is aborted. The FIGHT_CLEANUP step still happens.
  1. If the attacker has 0 attack power, the fight event is aborted.
  1. FIGHT: The minions will deal damage equal to their attack power to each other. The damage is dealt to both siamltaneously. The attacker deals damage first as far as damage triggers are concerned.
    1. Damage event is queued up and resolved as per the [Damage](#Damage) specifications.
  1. A Cleanup step happens here. Dead creatures are removed as part of that step.
  1. There is no AFTER_FIGHT triggers. Damage triggers can choose to trigger only on fight damage.
  1. FIGHT_CLEANUP:
    1. The attacker is Exhausted. This does not matter for the Inactive Player since all his minions become Restored at the start of his turn.
    1. If the attacker was a hero, he is exhaused. His weapon loses 1 durability, and is destroyed when it reaches 0 durability with associated effects. For heroes, exhaustion is separate for hero ability and attacking, if hero has not cast his ability he can still do so after attacking.
    
# Damage
1. Damage to multiple characters can be dealt in a single event.
1. AOE damage events should queue up the damage receivers in play order.
1. Damage is dealt in the following step.
  1. Damage to one or multiple characters is queued.
  1. PRE_DAMAGE : Pre damage triggers are triggered, in minion queue order, in play order.
    1. Example: Minion1 and minion2 are being dealt damage in that order, and trigger1 and trigger2 both trigger on damage. Trigger1 was played first. The order of triggers will be: Trigger1 on minion1, Trigger2 on minion1, Trigger1 on minion2, Trigger2 on minion2. This is true even if minion2 was played first, because in the ordering in the damage event minion1 is placed first.
    1. PRE_DAMAGE allows triggers to change the amount of damage, or to change targets.
  1. DAMAGE : Current life of all queued minions is reduced by the queued amount.
  1. POST_DAMAGE: Post damage triggers are fired. Their order is decided in the same way as before, chacaters in queued order, triggers in play order.
    1. Note: It is not possible for POST_DAMAGE triggers to change the event, as the damage has already been dealt.
  1. A cleanup step will usally follow.
  1. Note: A damage value of 0 will be ignored and no triggers will fire.
  
# Heal
1. Heal is exactly similar to damage, except characters gain health rather than lose health.
1. PRE_HEAL, HEAL, POST_HEAL

# Death

# Numbers

1. The game will use integers for all purposes.
1. The game will not use fractions for any reason, like health, attack, damage dealt, mana cost etc.
1. If certain calculations would lead to fractions, it will rounded up or down or to the nearest integer, as specified by the context.

<style>
Hiding here.

Notes include later

A spell may affect other objects than the player declared target of the spell. This is the effect of the spell text. Example: Deal 4 damage to target and 1 damage to all other minions of type X.

Triggered effects can have a trigger condition, and also an if condition.

MTG : Example: If an effect reads "All lands are creatures" and a land card is played, the effect makes the land card into a creature the moment it enters the battlefield, so it would trigger abilities that trigger when a creature enters the battlefield. Conversely, if an effect reads "All creatures lose all abilities" and a creature card with an enters-the-battlefield triggered ability enters the battlefield, that effect will cause it to lose its abilities the moment it enters the battlefield, so the enters-the-battlefield ability won't trigger.
Apply auras before battlecry?

 Each time an event puts one or more permanents onto the battlefield, all permanents on the battlefield (including the newcomers) are checked for any enters-the-battlefield triggers that match the event. ??? knife juggler throws a knife for itself
 
 603.6e. Some permanents have text that reads "[This permanent] enters the battlefield with . . . ," "As [this permanent] enters the battlefield . . . ," "[This permanent] enters the battlefield as . . . ," or "[This permanent] enters the battlefield tapped." Such text is a static ability--not a triggered ability--whose effect occurs as part of the event that puts the permanent onto the battlefield. ??? This causes faceless to pretend to be creature X for ALL purposes.
 
 603.8. Some triggered abilities trigger when a game state (such as a player controlling no permanents of a particular card type) is true, rather than triggering when an event occurs. These abilities trigger as soon as the game state matches the condition. They'll go onto the stack at the next available opportunity. These are called state triggers. (Note that state triggers aren't the same as state-based actions.) A state-triggered ability doesn't trigger again until the ability has resolved, has been countered, or has otherwise left the stack. Then, if the object with the ability is still in the same zone and the game state still matches its trigger condition, the ability will trigger again.
Example: A permanent's ability reads, "Whenever you have no cards in hand, draw a card." If its controller plays the last card from his or her hand, the ability will trigger once and won't trigger again until it has resolved. If its controller casts a spell that reads "Discard your hand, then draw that many cards," the ability will trigger during the spell's resolution because the player's hand was momentarily empty.

604. Handling Static Abilities
 
 TODO : transform
 
 spell copies may or may not trigger effects based on it says "cast"
 
</style>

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