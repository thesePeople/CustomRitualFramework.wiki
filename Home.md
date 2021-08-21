Welcome to the CustomRitualFramework wiki! Hopefully we'll have some documentation here soon

# modExtensions

## [RitualAttachableOutcomeEffectDef_TP_Custom](https://github.com/thesePeople/CustomRitualFramework/wiki/RitualAttachableOutcomeEffectDef_TP_Custom)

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