# Ritual Stage Classes

New classes written to help you better define ritual stages. Also includes some classes usable by DutyDef thinkTrees

## JobDrivers

### ``JobDriver_HaulToRitualSpot``

Used by the HaulToRitualSpot JobGiver to drive that job.

## JobGivers

### ``JobGiver_HaulToRitualSpot``

Gives Pawns a Job to haul Things to a ritual location (not necessarily a ritual spot, but any place the ritual was started).

* ``string thingDefName``

The defName of the Things being hauled.

* ``int maxDistance``

The maximum distance away from the ritual spot the Things can be to be counted for the ritual

* ``string stageId;``

This field is used to match this job to other classes that use stageId to decide on moving, checking for, and consuming Things. Each should actually occur in their own stage: Move, Check, Consume, but each of these needs a matching stageId. This should be unique even between rituals for each set of move/check/consume stages you have.

### ``JobGiver_MusicianPlayInstrument``

Allows a Pawn to play an Instrument as part of a ritual.

* ``List<string> thingDefNames;``

A list of targetable instruments. Valid entries are Harp, Harpischord, and Piano. A Drum is treated differently by Rimworld code, so can't be targeted by this class.

* ``int maxDistance = 8;`` 

Maximum distance from the ritual start location the Pawn will go to play an instrument.

## RitualStageActions

### ``RitualStageAction_ConsumeTHing``

Allows a ritual stage to consume (destroy) Things near the ritual location, for example in order to make offerings. This must be in its own stage, after the HaulToRitualSpot and before the ConsumeThing stages.

* ``string thingDefName``

defName of the Thing to consume

* ``int amountToConsume``

The amount of the Thing to conusme

* ``int lookDistance = 8``

How far from the ritual site the stage should look to conusme things. Not inhibited by Rooms or walls.

* ``string stageId``

The stageId this action is associated with. Must match the HaulToRitualSpot's stageId as well as the StageFailTrigger_ThingNotConsumed's stageId

## StageEndTriggers

### ``StageEndTrigger_ActionsComplete``

Simply runs pre- and post-actions and ends the stage, particularly useful for a RitualStageAction_ConsumeThing as that must be in its own stage. At a high level, used to just run an action on a stage.

### ``StageEndTrigger_NoFailures``

Using a new StageFailTrigger_Checkable abstract class, this ends the stage if none of the failure states are reached. These have to be one-time failures, typically checks for something being present. In the case of the offering/consumption rituals, used to end the stage if the Things were consumed.

### ``StageEndTrigger_ThingDeliveredOrTimeout``

Ends the stage once all Things have been delivered or after a specified number of ticks.

* ``string thingDefName``

defName of the Thing looking to be delivered.

* ``int amount = 1``

The amount of the Thing that must be delivered.

* ``int lookDistance = 8``

The distance, in cells, to look for the Things. When using for a consumption/offering ritual, definitely make this the same as the maxDistance and lookDistance of those.

* ``int ticksRemaining = 600``

The number of ticks your Pawns have to deliver the Things.

* ``string stageId``

String of the stageId for coordinating with the whole 'deliver, check, consume' triggers and jobs. 

### ``StageEndTrigger_ThingNotPresent``

A simpler check for the presence of a Thing, intended to provide optional stages based on buildings present. For example, the Ideoligious Service ritual has an optional opening music stage if an instrument is found - the specified musician will play music before the speech.

* ``List<string> thingDefNames``

List of Thing defNames that are acceptable to run the stage.

* ``int maxDistance = 8``

How far away, in cells, the Thing can be from the ritual start location.

## StageFailTriggers

### ``StageFailTrigger_ThingNotConsumed``

Used to make sure that a previous stage's RitualStageAction_ConsumeThing succeeded. StageFailTrigger_ThingNotConsumed must be placed AFTER a stage that has a preAction with RitualStageAction_ConsumeThings. Additionally, the stageId between the two must match (you can have two consume actions in one stage if you have two of these fail triggers and separate stageId names, but it's not recommended).

* ``string stageId``

As with the others, this is the stageId for the particular set of Classes that use it to coordinate between them for consuming offerings.

### ``StageFailTrigger_ThingNotPresentInArea``

Like the StageEndTrigger_ThingNotPresent but fails the ritual instead of the stage.

* ``List<string> thingDefNames``

List of Thing defNames that are acceptable to not fail.

* ``int maxDistance = 8``

How far away, in cells, the Thing can be from the ritual start location.