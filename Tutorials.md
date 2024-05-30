# Arena Music Injection Tutorial

This is a guide on how to add custom music to play on arena type maps in Monster Hunter: Rise.

## Overview

This section will explain the basic structure of MHR music and the process of adding music. If you want to skip to the tutorial, go to [here](#music-conversion).

MHR uses the music engine Wwise which stores the music as follows:

### PCK Files

Stores the actual sound tracks. It contains a list of `.wem` tracks, and each track is referenced by their Wem ID.

If we want to add music, we can either insert some `.wem` files into one of the existing `.pck` file, or we can create a new one and load it with another file. The wems need to be assigned with unique Wem IDs.

### BNK Files

Stores some metadata replated to the sound tracks. For example, if you have a monster's theme that plays from 0s to 20s, and then loop indefinitely between 20s and 100s, then these values (0, 20, 100) needs to be stored somewhere, and they are actually stored in a `.bnk` file. 

More specifically, a `.bnk` file contains a list of items. For the purpose of monster themes, we usually need to deal with the following types of items:
- Music track, which contains a Wem ID, the time to start playing, and the time to stop playing. Note that it does not directly stores the values such as 0s, 20s or 100s, but in a slight complicated way;
- Music segment, which is essentially a container of music tracks;
- Music state, which stores the value of some additionaly information such as the initial volumn;
- Music sequence container, which is the parent of music segments and music states. Using these child items, it defines a full sound track, including what to play, where to play and how to play;
- Switch container, which contains a list of ``triggers": it defines some tuples in the form of `(group_id, state_id)`, and link that to a specific music sequence container. If the game code query the Wwise engine with a certain tuple of ids, the audio engine would try to play the audio defined by the corresponding sequence container.

Note that for the same music, it usually have duplicated sequence containers and children but with basically the same data.

If we want to insert some new music, we would need to edit certain `.bnk` files by
1. Add a SeqCntr, 2 segments, 2 tracks and 2 states to the file. Each should have a unique UID. The tracks should reference the Wem ID you used in the `.pck` file, and the loop data needs to be edited accordingly;
2. Insert a new entry to the necessary switch containers. We need to assign it with a unique `state_id` and link it to the UID of the new SeqCntr.

### `WwiseMusicController`

This is a class in the game code which handles querying the Wwise engine. There's a few method such as `updateQuestMusic()` or `updateOneAreaQuestMusic()` that defines what music to play. 

Usually the code is hard to understand, but one thing I figured out is that on arena type maps, to allow Violet Mizutsune or Risen Shagaru Magala to play their own music, the game code have some specially handling. If the currently quest is the M8 Risen Shagaru Magala, `WwiseMusicController._OneAreaPriorityChangeOver` will be set to `True`. If so, `updateOneAreaQuestMusic()` would attempt to play music defined in `WwiseMusicController._SettingsData._OneAreaOverEmPriorityState`, which stores a `(group_id, state_id)`. In the corresponding `.bnk` file, the ID tuple reference a sequence container of Shagaru Magala's theme. Violet Mizutsunes's case is similar.

Therefore, if we set `_OneAreaPriorityChangeOver` to `True` with REFramework lua script, and change `_OneAreaOverEmPriorityState` to the new `state_id` we created for the `.bnk` file, the game would play the custom music we injected.

### tl;dr

In gist, the process is as follows:
1. Inject wems into `.pck` file;
2. In `.bnk` file, insert metadata of the track and add a trigger to the new wem;
3. Write a lua script to edit the fields of `WwiseMusicController`. In my mod [Arena Music Override](https://www.nexusmods.com/monsterhunterrise/mods/2515), I modify them based on the monster that the player is currently fighting. We can even do something fancier, such as changing the music if the monster's HP is below or threshold, or when the monster is enraged, etc.

## Music Conversion

## Loop Data

## Trigger

## REFramework Script
