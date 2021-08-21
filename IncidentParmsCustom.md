#IncidentParmsCustom

Used to specify IncidentParms when supplying an Incident for an outcome. Other than the custom fields below, any field in IncidentParms can be used, though exactly how that will end up working out is left as an exercise to the user. :)

## ``string myFaction;``

defName of a faction to use, for example for raids.

## ``string myRaidStrategy;``

defName of a raid strategy to use.

## ``string myRaidArrivalMode;``

defName of a raid arrival mode to use.

## ``bool useStoryteller = true;``

When set to true, uses the Storyteller to get IncidentParms based off what the Storyteller would be doing right now anyway. Overrides most of the other fields. Highly recommended.

## ``string threatLevel;``

defName of a threat level to use.

## ``bool scalePoints;``

When true, will attempt to scale Incident points based on the map's threat level.