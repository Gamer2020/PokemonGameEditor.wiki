Here is a list explaining the parameters in the roms.ini!

'Offsets are to be put in hex with no Prefix.

'Other values are in decimal unless otherwise noted.

[BPEE] 'The header of the game should be the first thing defined. This should be left the same as the original headers to better help identify what version you are using.

ROMName=Pokémon Emerald (English) 'This can be anything. It is a name for your benefit.

ItemData=5839A0 'Location of the item data.

AttackNames=31977C 'Location of the attack names.

TMData=616040 'Location of the TM/HM data.

ItemIMGData=614410 'Location of the pointers to the item images.

NumberOfItems=377 'Number of items in the game.

NumberOfAttacks=354 'Number of attacks in the game.

MoveTutorAttacks=61500C 'Location of the attacks taught by move tutors.

PokemonNames=3185C8 'Location of the Pokémon names.

NumberOfPokemon=412 'Number of Pokémon in the game.

NationalDexTable=31DC82 'Location of the national Pokedex table.

SecondDexTable=31D94C 'Location of the secondary Pokedex table.

PokedexData=56B5B0 'Location of the Pokedex table.

NumberOfDexEntries=387 'Number of Pokedex entries.

PokemonData=3203CC 'Location of the Pokémon data.

AbilityNames=31B6DB 'Location of the ability names.

NumberOfAbilities=78 'Number of abilities.

Pointer2PointersToMapBanks=84AA4 'The pointer to the table of pointers of map banks.

OriginalBankPointerX=485D60 'The bank pointers from a clean ROM are included in the ini to help better detect when a pointer has been changed.

NumberOfMapsInBankX=56 'In a clean ROM the number of maps in the bank.

MapLabelData=5A1480 'Location of the map labels.

NumberOfMapLabels=213 'Number of map labels.

PokemonFrontSprites=301418 'Location of the Pokémon front sprites.

PokemonBackSprites=3028B8 'Location of the Pokémon back sprites.

PokemonNormalPal=303678 'Location of the Pokémon normal pal table.

PokemonShinyPal=304438 'Location of the Pokémon shiny pal table.

PokemonAnimations=30A18C 'Location of the Pokémon animations. (Currently Emerald only)

IconPointerTable=57BCA8 'Location of the pointers to the Pokémon icons.

IconPalTable=57C388 'Location of the table of pal definitions for the icons.

CryTable=69DCF4 'Location of the cry table.

FootPrintTable=56E694 'Location of the table of pointers to the footprints.

PokemonAttackTable=32937C 'Location of the table of pointers to the attacks that are learned by leveling up.

PokemonEvolutions=32531C 'Location of the Pokémon evolutions.

TMHMCompatibility=31E898 'Location of the TM/HM compatibility data.

MoveTutorCompatibility=615048 'Location of the Move Tutor compatibility data.

EnemyYTable=300D38 'Table that defines how high the opponents Pokémon is in battle.

PlayerYTable=3021D8 'Table that defines how high your Pokémon is in battle.

EnemyAltitudeTable=305DCC 'Table that defines whether your opponent's Pokémon has a shadow? (It's been a while since I've played with these.)

AttackData=31C898 'Location of the attack data.

ContestMoveData=58C2B4 'Location of the contest move data.

ContestMoveEffectData=58CDCC 'Location of the contest move effects.

AttackDescriptionTable=61C524 'Location of the table of pointers to the attack descriptions.

AbilityDescriptionTable=31BAD4 'Location of the table of pointers to the ability descriptions.

StarterPokemon=5B1DF8 'Location of the starter Pokémon. (Currently RSE only)

StarterPokemonLevel=B1178 'Location of the Level of the starter Pokémon. (Currently RSE only)

StarterEncounterPokemon=32706 'Location of the Pokémon you fight in the starter event. (Currently RSE only)

StarterEncounterPokemonLevel=32714 'Level of the Pokémon you fight in the starter event. (Currently RSE only)

AttackAnimationTable=2C8D6C 'Location of the pointer table of attack animations.

BattleFrontierTrainers=5D5ACC 'Location of the Battle Frontier Trainer data. (Currently RSE only)

SlateportBattleTentTrainers=5DDA14 'Location od the Slatport Battle Tent data. (Currently Emerald only)

VerdanturfBattleTentTrainers=5DE610 'Location od the Verdanturf Battle Tent data. (Currently Emerald only)

FallarborBattleTentTrainers=5DF084 'Location od the Fallarbor Battle Tent data. (Currently Emerald only)

NumberOfBattleFrontierTrainers=300 'Number of trainers in the Battle Frontier.

NumberOfSlateportBattleTentTrainers=70 'Number of trainers in the Slateport battle tent.

NumberOfVerdanturfBattleTentTrainers=30 'Number of trainers in the Verdanturf Battle tent.

NumberOfFallarborBattleTentTrainers=30 'Number of trainers in the Fallarbor battle tent.

TrainerClasses=30FCD4 'Location of the Trainer class names.

NumberOfTrainerClasses=65 'Number of trainer classes.

BattleFrontierPokemon=5D97BC 'Location of the Pokémon data for the battle frontier.

SlateportBattleTentPokemon=5DE02C 'Location of the Pokémon data for the Slateport Battle tent.

VerdanturfBattleTentPokemon=5DEC28 'Location of the Pokémon data for the Verdanturf Battle tent.

FallarborBattleTentPokemon=5DF96C 'Location of the Pokémon data for the Fallarbor Battle tent.

NumberOfBattleFrontierPokemon=882

NumberOfSlateportBattleTentPokemon=70

NumberOfVerdanturfBattleTentPokemon=45

NumberOfFallarborBattleTentPokemon=45

BattleFrontierHeldItems=5CECB0

NumberOfBattlefrontierHeldItems=62

NumberOfTilesInTilset3DF71C=8F

NumberOfTilesInTilset3DF734=15D

NumberOfTilesInTilset3DF74C=17A

NumberOfTilesInTilset3DF764=197

NumberOfTilesInTilset3DF77C=1FF

NumberOfTilesInTilset3DF794=1B8

NumberOfTilesInTilset3DF7AC=16F

NumberOfTilesInTilset3DF7C4=117

NumberOfTilesInTilset3DF7DC=15F

NumberOfTilesInTilset3DF7F4=1C7
NumberOfTilesInTilset3DF80C=A7
NumberOfTilesInTilset3DF824=CA
NumberOfTilesInTilset3DF83C=FE
NumberOfTilesInTilset3DF86C=1FF
NumberOfTilesInTilset3DF884=C6
NumberOfTilesInTilset3DF89C=120
NumberOfTilesInTilset3DF8B4=E7
NumberOfTilesInTilset3DF8CC=19D
NumberOfTilesInTilset3DF8E4=39
NumberOfTilesInTilset3DF8FC=67
NumberOfTilesInTilset3DF914=65
NumberOfTilesInTilset3DF92C=9E
NumberOfTilesInTilset3DF944=79
NumberOfTilesInTilset3DF95C=FF
NumberOfTilesInTilset3DF974=37
NumberOfTilesInTilset3DF98C=47
NumberOfTilesInTilset3DF9A4=43
NumberOfTilesInTilset3DF9BC=1FF
NumberOfTilesInTilset3DF9D4=F7
NumberOfTilesInTilset3DF9EC=52
NumberOfTilesInTilset3DFA04=143
NumberOfTilesInTilset3DFA1C=143
NumberOfTilesInTilset3DFA34=143
NumberOfTilesInTilset3DFA4C=143
NumberOfTilesInTilset3DFA64=26
NumberOfTilesInTilset3DFA7C=3A
NumberOfTilesInTilset3DFA94=25
NumberOfTilesInTilset3DFAAC=8F
NumberOfTilesInTilset3DFAC4=E8
NumberOfTilesInTilset3DFADC=8E
NumberOfTilesInTilset3DFAF4=C3
NumberOfTilesInTilset3DFB0C=9D
NumberOfTilesInTilset3DFB24=EB
NumberOfTilesInTilset3DFB3C=DF
NumberOfTilesInTilset3DFB54=79
NumberOfTilesInTilset3DFB6C=1FF
NumberOfTilesInTilset3DFB84=5F
NumberOfTilesInTilset3DFB9C=52
NumberOfTilesInTilset3DFBB4=44
NumberOfTilesInTilset3DFBCC=95
NumberOfTilesInTilset3DFBE4=3C
NumberOfTilesInTilset3DFBFC=BC
NumberOfTilesInTilset3DFC14=47
NumberOfTilesInTilset3DFC2C=74
NumberOfTilesInTilset3DFC44=FB
NumberOfTilesInTilset3DFC7C=14B
NumberOfTilesInTilset3DFC94=1FF
NumberOfTilesInTilset3DFCAC=19E
NumberOfTilesInTilset3DFCC4=1AA
NumberOfTilesInTilset3DFCDC=15F
NumberOfTilesInTilset3DFCF4=15B
NumberOfTilesInTilset3DFD0C=B0
NumberOfTilesInTilset3DFD24=DC
NumberOfTilesInTilset3DFD3C=19D
NumberOfTilesInTilset3DFD54=34
NumberOfTilesInTilset3DFD6C=42
NumberOfTilesInTilset3DFD84=1CF
NumberOfTilesInTilset3DFD9C=1C2
NumberOfTilesInTilset3DFDB4=5D
NumberOfTilesInTilset3DFDCC=10C
NumberOfTilesInTilset3DFDE4=42
NumberOfTilesInTilset3DFDFC=30
IconPals=DDE1F8
CryConversionTable=31F61C
ShadowFronts=1000000
ShadowPals=1002660
ShadowBacks=1007320
JamboLearnableMovesTerm=0000FF
StartSearchingForSpaceOffset=E3CF64
FreeSpaceSearchInterval=100
NumberOfEvolutionsPerPokemon=5
NumberOfEvolutionTypes=15
EvolutionName0=None
EvolutionName1=Happiness
EvolutionName2=Happiness (Day)
EvolutionName3=Happiness (Night)
EvolutionName4=Level
EvolutionName5=Trade
EvolutionName6=Trade w/ Item
EvolutionName7=Item
EvolutionName8=Atk > Def
EvolutionName9=Atk = Def
EvolutionName10=Atk < Def
EvolutionName11=High Personality
EvolutionName12=Low Personality
EvolutionName13=Allow Pokemon Creation
EvolutionName14=Create Extra Pokemon
EvolutionName15=Max Beauty
Evolution0Param=none
Evolution1Param=evolvesbutnoparms
Evolution2Param=evolvesbutnoparms
Evolution3Param=evolvesbutnoparms
Evolution4Param=level
Evolution5Param=evolvesbutnoparms
Evolution6Param=item
Evolution7Param=item
Evolution8Param=evolvesbutnoparms
Evolution9Param=evolvesbutnoparms
Evolution10Param=evolvesbutnoparms
Evolution11Param=evolvesbutnoparms
Evolution12Param=evolvesbutnoparms
Evolution13Param=evolvesbutnoparms
Evolution14Param=level
Evolution15Param=evolvesbutnoparms