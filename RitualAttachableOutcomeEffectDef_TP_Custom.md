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

### ``string trait;``
 
The defName of a trait to add (or remove if the following flag is set) to pawns in the appliesTo list (see below).

### ``bool removeTrait = false;``
 
If set to true, will remove the trait specified in trait from pawns in the appliesTo list (see below).

### ``float traitDegree = 0f;``

If trait is defined and removeTrait is false or unspecified, this is the degree of the trait to be added. Used only for spectrum traits.

### ``bool traitForced = false;``

When the trait is added to the pawn, you can choose whether to set the forced flag on it. Defaults to false if this is unspecified.

### ``int psylinkLevel = 0;``

If supplied as non-zero, will alter the psylink level of pawns in the appliesTo list by the specified amount.

### ``List<string> appliesTo;``

A list of roleIds to apply the outcome to. It's important to note that the roleIds are the ritual roles, which may or may not have anything to do with the IdeoRoles. If this is not supplied, it defaults to applying to all the pawns who were involved in the ritual. The appleisTo list is used with hediffs to add, hediffs to remove, thoughts, inspirations, abilities, and traits.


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

### ``string incident;``

The defName of an incident to trigger on this outcome.

### ``IncidentParmsCustom incidentParms;``

Supplies IncidentParms to the Incident specified in incident. Syntax is as follows: ``<incidentParms Class="TPRitualAttachableOutcomes.IncidentParmsCustom">``, followed by [IncidentParmsCustom](https://github.com/thesePeople/CustomRitualFramework/wiki/IncidentParmsCustom) fields.

### ``float suppression = 0f;``

Amount of suppression as a percentage to offset for any slaves who participate. 1.0f = 100%.

### ``float willReduction = 0f;``

Amount of will to reduce by for any prisoners who participate - an actual flat value.

### ``float resistanceReduction = 0f;``

Amount of resistance as a percentage to offset for any prisoners who participate. 1.0f = 100%.

### ``float certainty = 0f;``

Amount of Ideoligion certainty to offset for anyone who participates. Uses the flat value for participants of the ritual's Ideoligion and -1 * listed value for those of other Ideoligions. (Thus a positive certainty supplied increases it for co-ideoligionists and decreases for others, with the reverse if a negative value is supplied, for example if you want a ritual that decreases faithful certainty on a bad outcome.)

### ``bool addInnerPawn = false;``

Currently only used when targeting caskets (grave, sarcophagus), when set to true allows for targeting of the innerPawn. (Also currently only used for resurrection rituals)

### ``bool applyToInnerPawn = false;``

When addInnerPawn is true, if applyToInnerPawn is also true this will apply any effects listed to the pawn. Currently only used for resurrection rituals as well, to give effects to a Pawn on resurrection. 

### ``bool resurrect = false;``

When set to true, if addInnerPawn is also true, will resurrect a Pawn from a ritual started at a casket.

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
 
