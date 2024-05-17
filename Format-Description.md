`AnimalWell.sav` is a monolithic file containing “global” state info (figurines, etc), individual save slots, and game options all wrapped up into one. It has a fixed size of 479,360 bytes (at least at time of writing), so any given bit of information can be hardcoded with an index, if you’re looking to look something up.

# Unknowns/TODO

- A number of the variable sizes are sort of guesses, especially the ones where I’ve marked ‘em with a question mark.
- At least \*some\* of the bitfields, like the eggs, I assume we’d all like to get properly enumerated. Ditto chests, etc. For stuff like fruit + firecrackers, I imagine probably nobody cares about exactly which ones have been nibbled on
  - For chest-bound collectibles like eggs, etc, we may want to associate the collectible to the chest it came from, so both could be toggled at once?
- Finding out the exact length of a lot of those bitfields, though
- Stopwatch
  - Speedrun records? Though I think the actual numbers are tied in the slots, not the “global” info.
- K Medal
- Matches, Keys
  - And \*unlocked\* doors, yeah?
- Flames (and associated putting-’em-in-pedestals)
- Bunnies
  - Wanted to see if there was a seed in there which determines which mural section you get. Possible to solve the puzzle on your own w/ a save editor, if so!
- Torus Warp
- Mock Disc shrines
- Circular Well areas
- Caged cats
- Animal wheels for elevators/conveyors
- Demolitions
- Endgame stuff in general? Flight mode. (Stethoscope?)
- Cranked Platforms
  - Probably nobody would care, might not be worth it. I did start playing with them briefly; they seem to be a u16 with some kind of strange bounds? They start at 0 but as soon as you start cranking, the numbers seem to reset and as they “fall” they’re actually closer to the higher bound than the lower one? Anyway, probably not worth it, but their state _is_ saved in here.
- B.B. Wand
- If you load with an invalid checksum (triggering Manticore Fun), and then save the game, does the Manticore persist when reloaded? I assume so, so the question would be: does the game just continue to save an invalid checksum, or does it set some other flag?
- Two bytes before the death counter, there’s some other value which seems to get incremented. On first death it goes from `0x00` to `0x04`. On my first-playthrough save slot it’s up to `0x62` (with a death counter of `0x32`)...
- Waveform puzzle

# Header Info

The first u32 of the file is presumably a version field – was 2 at one point during prerelease, and as of writing is 9. Probably worth checking this if you’re writing any tools.

The byte at `0xC` is the last-active save slot (0, 1, or 2), used by the main menu “continue” option.

The single byte at `0xD` is an XOR-based checksum of the entire file. If the checksum doesn’t match, the game will spawn a Manticore friend to help you play with your internal organs more efficiently. Fortunately it’s simple to compute: simply start with 0, and walk through the file XORing each byte into the previous result (making sure to skip any existing checksum byte in the file). Sample code to “fix” the checksum on a file on-disk can be found here: <https://gist.github.com/apocalyptech/8f8815c06bde9cd46d5170e1548c1e66>

`0x10` is a u32 bitfield containing figurine unlocks:
- `0x00001` - Figurine 1 (?)
- `0x00002` - Figurine 2 (?)
- `0x00004` - Figurine 3 (?)
- `0x00008` - Souvenir Cup
- `0x00010` - Origami Rabbit
- `0x00020` - Rabbits
- `0x00040` - Owl
- `0x00080` - Decorative Rabbit
- `0x00100` - Fish
- `0x00200` - Donkey
- `0x00400` - Cat
- `0x00800` - mama cha
- `0x01000` - Giraffe
- `0x02000` - Incense Burner
- `0x04000` - Peacock
- `0x08000` - Otter
- `0x10000` - Duck

I suspect that trophy info, and stuff like stopwatch unlocks, are found in the first bit of header of the file, prior to the first save slot, though I have not yet validated that.

# Slot Data

Save slot indexes in the file:

- `0x00018` - Slot 0
- `0x27028` - Slot 1
- `0x4E038` - Slot 2

Each slot is exactly 159,760 bytes. The game options start immediately after, at `0x75048`.

**NOTE:** When I mention any file indexes from here on out in the “Slot Data” section, they’ll be _relative_ to the save slot. So if I say something’s at `0x108`, that means that for slot 0 it lives at `0x120`, for slot 1 it lives at `0x27130`, etc.

## General Info

Load Screen timestamp: `0x0` (right at the beginning!)

- Two bytes for the year, and then one each for month, day, hour, minute, and second.

Step Count: `0x108` - u32?

Times Saved: `0x1A8` - u16?

Health: `0x1B4` - u8

- **Note:** Presumably this is only “regular” health

Timing (for Stopwatch / Speedrunning) - u32

- These are measured in “ticks.” The game runs at 60Hz, so the unit is **not** milliseconds. Don’t try to just plug it into a usual date-handling library without accounting for that first!
- `0x1BC` - Elapsed time _in-game_. The game does not actually report this anywhere to the user, that I’m aware of
- 1x1C0 - Elapsed time _including paused time._ This is what’s reported to the user and checked for speedrun figurines, etc.

Times Died: `0x1E4` - u16

- The skulls in the B.B. Wand / Souvenir Cup / Smiley Code / Skull room dynamically change depending on this value; don’t need to look for those separately.

Spawn Point:

- Turns out these are coordinates, not save-point indexes! Two u32s, describing the X and Y room to spawn in. You can set these to rooms which don’t have telephones and you’ll spawn in there. Spawning outside the map boundaries just gives you a featureless black screen and an inability to do anything but access the Esc pause menu, alas.
- X coord: `0x1D4`
- Y coord: `0x1D8`

## Equipment Unlocks

Currently-selected Equipment: `0x1EA`

- This is **not** a bitfield; it’s actually just a numeric ID. I have yet to enumerate which IDs go with which bits of equipment, but the two I know of are:
  - `0x01` - Firecrackers
  - `0x05` - Disc
- If you unlock any equipment via save editing but leave this field at `0x00` (such as if you’re editing a brand-new slot before it’s picked up any equipment), equipment-swapping will be in a semi-non-working state. Next/Prev equipment buttons won’t work, and if you only have a single equipment item, you can’t enable it via the inventory screen, either. If you have _more than one_ equipment item in your inventory, you _can_ select one of them from the inventory screen, at which point all the equipment keys should work as intended. Bottom line, if you’re enabling equipment with save editing, just be sure to make sure this field is set to one of the items you’ve added to the save.

Firecracker Count: `0x1B3` - u8

- **Note:** You do need to actually unlock firecrackers below (and set the currently-selected equipment above, if this is a fresh save) – merely adding firecrackers will _not_ let you use them if you haven’t unlocked them yet.

Equipment Unlock Bitfield: `0x1DC` - u16

- `0x02`: Firecrackers
- `0x04`: Whistle
- `0x08`: Lantern
- `0x10`: Top
- `0x20`: Disc _(Note: if you give this to yourself without also setting the as-yet-not-figured-out Mock Disc statuses, you’ll find yourself with a persistent friend following you around.)_
- `0x40`: B. Wand
- `0x80`: Yoyo
- `0x100`: Slink
- `0x200`: Remote
- `0x400`: Ball
- `0x800`: Wheel
- `0x1000`: UV Light

_(_**_TODO:_** _Have not yet looked into how the B.B. Wand is unlocked)_

## Other Inventory Unlock Bitfields

Not sure if it makes sense to group this separately from the “equippable” items, but these are items which show up in your inventory but which you don’t directly use (except in specific locations, like keys).

`0x1DE`

- `0x02`: S Medal
- `0x08`: House Key (I think, could have that switched with Office)
- `0x10`: Office Key (I think, could have that switched with House)
- `0x20`: Unused Key _(literally not used in the game at all)_
- `0x40`: E Medal
- `0x80`: Fanny Pack

## Map Unlock Bitfield

This bitfield controls what aspects of the map you’ve got unlocked.

`0x1ED`

- `0x02` - The map itself
- `0x04` - Stamp
- `0x08` - Pencil

## Egg Bitfields

I suspect (but don’t know for sure yet) that all eggs are near this point in the data, in a single large bitfield. Presumably that’d mean a big ol’ bitfield of 8 bytes. 0 means you don’t have the egg yet, 1 means you’ve got it. Setting these flags _does not_ do anything to the chests they come from, but it doesn’t appear to harm anything if you give yourself an egg, and then go collect it from the “proper” chest later.

Known locations:

- `0x18E` - includes the Clover egg, and seven others which sit next to it in the Egg Room

## Chest Bitfields

I suspect (but don’t know for sure yet) that all chests are near this point in the data, in a single large bitfield. 0 means the chest has not been opened yet, 1 means you’ve looted its contents. Note that merely setting a chest to open does **not** give you whatever was in that chest.

`0x126`

- `0x04` - Stamp Chest (in Egg Room)

`0x127`

- `0x20` - Map Chest

`0x12A`

- `0x01` - Clover Egg Chest

`0x12C`

- `0x10` - Fanny Pack Chest

## Squirrel-Frightening Bitfields

I suspect (but don’t know for sure yet) that all squirrels are near this point in the data, in a single large bitfield. 0 means the squirrel is happily eating a nut, 1 means you scared it away. _(_**_Note:_** _I assume that these go to 1 when you steal a nut, too. Have not tested that, though!)_

`0x19C`

- `0x20`: The first squirrel you see in the game

## Ghost-Frightening Bitfields

I suspect (but don’t know for sure yet) that all ghosts are near this point in the data, in a single large bitfield. 0 means the ghost is ready to give you a fright, 1 means you scared it away. _(_**_Note:_** _I do not yet know how this interacts with lighting candles.)_ These values should get set back to 0 if you die, though once again I don’t know how that interacts with candles.

`0x1E7`

- `0x01` - The ghost “blocking” the way to the map pickup and exit to the larger map, at the beginning.
- `0x04` - The ghost you’re intended to frighten off first, after picking up fireworks for the first time.

## Door Bitfields

First: the door buttons. I suspect (but don’t know for sure) that all door buttons are near this point in the data, in a single large bitfield. 0 means the button has not been pushed, 1 means the button has been pushed. The lights on the doorway are tied to this as well. Marking all necessary buttons as pushed technically _does not_ open the door, but as soon as you enter a room with all pushed-down buttons, the door will open anyway, so it’s not really that important

`0x148`

- `0x80`: The first button you come across if heading to pick up firecrackers for the first time

`0x149`

- `0x01`: The second button (across the water)
- `0x04`: The final button (after going underneath)

Now, the doors themselves. Again, I suspect (but don’t know for sure) that all doors are near this point in the data, in a single large bitfield. 0 means the door is closed, 1 means the door is open. You can set a door to open without having any of the buttons pressed down. _(I’m not sure exactly what happens if you then_ **_press_** _one of the buttons, though.)_

`0x137`

- `0x04`: The door opened by the buttons described above, in front of the intended first-time firecracker pickups

There’s a second class of doors in the game which aren’t opened by buttons but by other means (such as keys). The one that I’ve investigated so far is just the Fanny Pack door (which AFAIK does \*not\* require a key), but this is definitely a bitfield:

`0x1EC`

- `0x04`: Fanny Pack door

## Fruit Bitfields

So far all I’ve looked at is the first couple “regular” fruits. Again, I suspect (but don’t know for sure) that all fruits are near this point in the data, in a single large bitfield. 0 means the fruit is still available, 1 means the fruit has been consumed. These bitfields should all get reset to 0 when you die.

Known locations _(I did not try to enumerate the specific fruits at all, yet)_:

- `0x178`

## Firecracker Bitfields

Again, I suspect (but don’t know for sure) that all firecracker plants are near this point in the data, in a single large bitfield. 0 means the firecracker is still available, 1 means that it’s been harvested. These bitfields should all get reset to 0 when you die.

Known locations (these are all in that first intended firecracker-pickup area):

- `0x178`
- `0x179`
- `0x17A`

## Minimap

“Basic” minimap data is stored as a single bit for each “pixel” of the minimap. The game engine fills in the colors as-appropriate, and will update the map depending on the actual game state (if walls have been demolished, etc).

Each minimap room is 4`0x22` pixels, so that’s five bytes for a single row across a room, and 110 bytes total for the room. Even though the playable game area is 16x16 rooms, the minimap (and the _actual_ map, technically), is 2`0x24`, with the 16x16 playable area centered in there. There are four empty rows of rooms on the top+bottom, and two columns of empty rooms on the sides. So, that yields 52,800 bytes of info for the minimap as a whole.

Structurally, it’s stored sort of like an image; one big row at a time. So the _entire_ first row comes first (for all rooms at the “top”), then the next row down, etc. The minimap starts at `0x3EC` and runs up until `0xD22C` (non-inclusive).

Immediately after the “main” minimap data area is a single (presumably unused) byte, and then another chunk of 52,800 bytes which describe the “pencil” data which can be drawn by the user. It’s in the same format as the main minimap data. That starts at `0xD22D` and runs up until `0x1A06D` (non-inclusive).

Stamps are stored earlier in the game data, starting at `0x225`. The first bit of data is a u8 describing how many stamps have been placed. Next is a u16 which stores the stamp icon that’s currently selected by the user. The values are:

- 0: Chest
- 1: Heart
- 2: Skull
- 3: Diamond-or-whatever
- 4: Spiral
- 5: Flame
- 6: Diamond “grid”
- 7: Question Mark

(a u16 is a bit overkill for that, but it’s what the game seems to use).

Then after that are 64 slots for stamp descriptions. The game will compact them into a consecutive list as stamps are deleted, so you don’t need to check for “null” stamps or anything; just read in however many the save says are there. The format of each stamp is:

1. u16 - x coordinate (in minimap pixels)
2. u16 - y coordinate (in minimap pixels)
3. u16 - icon, using the same values as above

The stamp data should end at byte `0x3A7` (so `0x3A8` would be the next-free byte for other data).

# Game Options

ANIMAL SICK has pretty thoroughly figured that section out – we’ll paste that in here once we get permission for that. The options start just after the last save slot, at `0x75048`.
