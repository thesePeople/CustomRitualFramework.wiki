Welcome to the CustomRitualFramework wiki! Hopefully we'll have some documentation here soon

# modExtensions

## RitualAttachableOutcomeEffectDef_TP_Custom

The real meat and potatoes of creating custom outcomes, both attachable and (despite the name) as an effect of a new custom ritual. This is a modExtension, and it's available on **RitualAttachableOutcomeEffectDef** and **RitualOutcomeEffectDef**. It has a number of fields available:


### ``List<int> triggerPositivityIndex =  new List<int>();``

A list of ints that correspond to the ritual outcome's positivity index. This particular RitualAttachableOutcomeEffectDef_TP_Custom will only apply to the list of positivity indices supplied. Note that for a RitualAttachableOutcomeEffect, unless onlyPositiveOutcomes (see below) is set to false, the outcome will still only apply on positive outcomes.  


### ``bool onlyPositiveOutcomes = true;``

In a RitualAttachableOutcomeEffect, if this is set to false the attachable outcome can be applied on negative positivity indices. This is handy when combined with the triggerPositivityIndex for creating high risk/high reward rituals. 


### ``List<string> hediffToAdd;``

The defNames of hediffs to add to pawns in the appliesTo list (see below). When combined with your own custom hediffs, this allows rituals to produce many different kinds of effects and buffs. 


### ``float hediffSeverity = 0f;``

If a hediffToAdd is specified, you may also optionally provide a severity for it to start at. This severity is applied to each hediff if you've included a list. (To specify hediffs at different severities, use additional nodes, see below).


### ``string bodyPart;``

If a hediffToAdd is specified, you may also optionally provide a body part for it to apply to. The body part is used for each hediff if you've included a list. (To specify hediffs on different body parts, use additional nodes, see below).


### ``List<string> hediffToRemove;``

The defNames of hediffs to be entirely removed from pawns in the appliesTo list (see below). This removes all instances of the named hediffs.


### ``string thought;``

The defName of a thought to add to pawns in the appliesTo list (see below).


### ``string inspiration;``

The defName of an inspiration to add to pawns in the appliesTo list (see below).


### ``string abilityToAdd;``
 
The defName of an ability to add to pawns in the appliesTo list (see below).


### ``List<string> appliesTo;``

A list of roleIds to apply the outcome to. It's important to note that the roleIds are the ritual roles, which may or may not have anything to do with the IdeoRoles. If this is not supplied, it defaults to applying to all the pawns who were involved in the ritual. The appleisTo list is used with hediffs to add, hediffs to remove, thoughts, inspirations, and abilities.


### ``bool appliesToRandom = false;``

If this is set to true, a random pawn from the appliesTo list is chosen instead of all pawns. 


### ``bool invertApply = false;``

If this is set to true, it applies to all pawns _except_ the roles listed in the appliesTo list. This is often used to target all the spectators.


### ``bool forEachPawn = false;``

If this is set to true, the outcome is applied once for each pawn in the appliesTo list. When this is combined with nodes and randomFromNode (see below) this has the effect of choosing a different node in the list of nodes for each pawn. This means that each pawn can get a different hediff, thought, and/or inspiration. The "random buff per pawn" example attachable effect shows how this can be be set up.
 

### ``string item;``

The defName of a ThingDef corresponding to an item to drop from the sky for this outcome.


### ``IntRange baseAmount;``

The number of items specified in 'item' that should be spawned. It can be 0.


### ``IntRange amountPerPawn;``

An additional number of items to be spawned beyond the baseAmount for each pawn involved in the ritual. It can also be 0.


### ``bool spawnNearRitual = false;``

If set to true, the items drop as near the ritual target as it can get without punching a hole through the roof. By default on false, the items spawn anywhere valid for a drop pod drop.


### ``string weather;``

The defName of a weather to transition to on this outcome. Handy for creating rain dances to put out forest fires!


### ``string letterLabel;``

The label for a letter to send on this outcome. (In addition to the default ritual outcome report.)


### ``string letterText;``

The text for a letter to send on this outcome. (In addition to the default ritual outcome report.)


### ``string letterType = "positive";``

Valid values for this field are "positive", "negative", and "neutral". Determines the type of letter for the above letter fields.


### ``List<RitualAttachableOutcomeEffectDef_TP_Custom_Node> node;``

RitualAttachableOutcomeEffectDef_TP_Custom_Node is a class that inherits from RitualAttachableOutcomeEffectDef_TP_Custom. It has all the fields of its parent class available, including this one, which means these are nestable. This node is used to provide different sets of outcomes. For example, in the parent RitualAttachableOutcomeEffectDef_TP_Custom, there may be a hediff that applies to the ritual's speaker, and in the child node, a thought that applies to everyone except the speaker. Different positivity indices _can_ be supplied in a node, but it will still obey its parent's positivity index list. A typical method of providing a different outcome for each positivity index is to supply a parent with no positivityIndex list, and a list of child nodes that each have different lists. 


### ``bool randomFromNode = false;``

When this is set to true, a random child node from the current level's list of nodes is chosen to be applied. 


### ``float weight = 1f;``

Weight can be used if the node's parent is using randomFromNode. This causes the nodes to have an unequal chance of being selected, with higher weighted nodes being more likely. The weights of a list of child nodes should add up to 1, so essentially it's the percentage chance of the node being selected. 
 
## Precept_Ritual_Custom

This is a modExtension available on a *PreceptDef* with a preceptClass of Precept_Ritual. It has the following fields:


### ``int coolDownDays = 20;``

If this is supplied, it overrides the ritual's cooldown. Currently, the time display on the Gizmo is incorrect, but the tooltip shows the correct values. This is handy for creating rituals without attachable effects that have minor but more repeatable effects, such as the general thoughts pawns get from the ritual. It can also be used for rituals with more powerful outcomes and longer cooldowns.

 
# New RitualBehaviorWorker worker classes

## RitualBehaviorWorker_Speech_Custom

The RitualBehaviorWorker_Speech worker class expects an IdeoLeader role, and a ritual with that worker class can't be performed unless the Leader is assigned even if the ritual doesn't involve them. RitualBehaviorWorker_Speech_Custom can be used to create speeches that can be given by a different Ideo role.


# New RitualRole classes

## RitualRoleColonistPrisonerOrSlave

As it says on the tin, allows any colonist, prisoner, or slave of the colony to be supplied for the role.


## RitualRolePrisonerOrSlave_NonDuel

The RitualRolePrisonerOrSlave class is used only for the duel ritual and as such only allows prisoners or slaves that are capable of fighting. The RitualRolePrisonerOrSlave_NonDuel does not check for fighting capability so that prisoners or slaves can be selected for new rituals where they don't have to fight.


# New RitualObligationTrigger classes

## RitualObligationTrigger_Event

Has properties of eventDefName and removeAfterTicks. When you specify an eventDefName the obligation triggers for that event. removeAfterTicks removes the obligation after that many ticks if the ritual doesn't take place. The obligation is also removed if the ritual is held.