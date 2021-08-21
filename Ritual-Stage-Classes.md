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

Allows a ritual stage to consume (destroy) Things near the ritual location, for example in order to make offerings.

* ``string thingDefName``

defName of the Thing to consume

* ``int amountToConsume``

The amount of the Thing to conusme

* ``int lookDistance = 8``

How far from the ritual site the stage should look to conusme things. Not inhibited by Rooms or walls.

* ``string stageId``

The stageId this action is associated with. Must match the HaulToRitualSpot's stageId as well as the StageFailTrigger_ThingNotConsumed's stageId

## StageEndTriggers

## StageFailTriggers