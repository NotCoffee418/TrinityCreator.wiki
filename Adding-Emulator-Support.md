
# Importing a profile
You found an unofficial emulator profile online or and would like to add use it with TrinityCreator.

Simply copy the file to `My Documents\TrinityCreator\Profiles`.

Then select the profile in the top menu under `Config > Choose Emulator Profile` and get creating!

# Creating a profile
## tl;dr
Most emulators are forks from eachother and have a similar database structure. So it's recommended to modify an [existing profile](https://github.com/NotCoffee418/TrinityCreatorProfiles) rather than creating a fresh one.
1. Go to the top menu and click on `Advanced Tools > Profile Creator`.
2. Either `Load profile from file` to modify an existing profile or create one from scratch.

Notes:
- You don't need all fields. Some are intended to support different database structures and contradict eachother. (See below)
- Make sure to change the profile info to accurately describe which profile it supports.
- Revisions should only be used when adding new functionality or fixing a bug. If your emulator has changed it's database structure in an update, you should create a new profile for this version.
## Video Tutorial
[![Video Tutorial](http://img.youtube.com/vi/UNXz33NpTf0/0.jpg)](http://www.youtube.com/watch?v=UNXz33NpTf0 "Trinity Creator: Adding Emulator Support using the Profile Creator tool")
## Long version
### Introduction
Since v1.1 you're able to (relatively) easily add support for emulators which are not supported by default, rather than having to rely on me adding support for your specific version of an emulator.

There are few restrictions, however some tools may not work for newer versions of the game (Cataclysm and newer) since these often require additional non-default data that the application cannot provide at this time.

In the Profile Creator tool you can view all the fields that Trinity Creator can export. Aside from those you can also export blank fields and duplicate fields for databases that don't provide default values for unsupported columns.

### Before you get started
* Use Google. Maybe someone else has already shared a profile for your emulator & WoW/DB version.
* If you create a working profile, please feel free to add it with a pull request or by [opening an issue](https://github.com/NotCoffee418/TrinityCreatorProfiles/issues/new) with the profile file attached.


### Getting started
1. Open Profile Creator tool. You can find it inside Trinity Creator at the top menu under `Advanced Tools > Profile Creator`.
2. a) Skip the next steps if you're creating a profile from scratch
b) [Find a profile](https://github.com/NotCoffee418/TrinityCreatorProfiles) that's similar to your emulator.
eg. If you want to support a repack forked from TrinityCore 3.3.5a then pick the TrinityCore 3.3.5a profile.
3. Download the profile to `My Documents\TrinityCore\Profiles`.
You can do this by clicking the profile, Right-clicking the "Raw" button at the top right > "Save link as".
4. In the Profile Creator click on `Load profile from file` and select the downloaded profile.

### Creating a profile
**Profile Info**

Profile Info is mostly explanatory. It's the identifying information for the profile that shows up in the Profile Selection menu.

`GameVersion` is the one exception. It MUST conform to these requirements or the application will start throwing errors.

Requirements: 
- Must contain `.`
- Everything before the first `.` must be numeric (int parsable).

| Acceptable | Not acceptable: |
|--|--|
| 1.12 | ~~WoW 1.12~~ |
| 1.12.2 | ~~335~~ |
| 3.3.5a | ~~a5.3.3~~ |

**Creator Tabs**

These are `Item`, `Creature`,  `Quest`, `Loot` and`Vendor`. Possibly a few more in the future.

You will find that these have 4 columns. 3 with a textbox and one with a checkbox.

### Understanding how profiles work
All profile files will look something like this when saved:
#### Profile Structure
```json
{
  "Name": "Profile Name",
  "EmulatorName": "TrinityCore",
  "GameVersion": "3.3.5a",
  "DatabaseVersion": "Database version or date",
  "Revision": 5,
  "Author": "Author Name",
  "UpdateUrl": "Optional URL where users can manually download updates",
  "Creature": {
    "creature_template": {
      "Entry": "entry",
      "ModelId1": "modelid1",
    },
    "creature_template_addon": {
      "Mount": "mount",
	  ...
    }
  },
  "Quest": {
    "quest_template": {
      "EntryId": "ID",
      ...
    },
    ...
  },
  "Item": {
    ...
  },
  "Loot": {
    "%t_loot_template": {
      "Entry": "Entry",
      ...
    }
  },
  "Vendor": {
    ...
  },
  "LookupTool": {},
  "CustomFields": {    
    "creature_template_addon": {
      "Creature.Entry": "entry"
    },
	...
  }
}
```

#### Structure Meaning
Let's look at the first lines of that structure and figure out what it all means.











**Database Table**

`<Table Name="creature_template">`

`Table` indicates that all child values will be exported to the database table with the `<Table>`'s `Name`.

You can have multiple `Table`s per TrinityGroup as this is required for some values on most emulators, but it's not required.

**IMPORTANT NOTE:** The names of `TrinityItem`, `TrinityQuest`, etc must remain the same for the profile to work. It's not in reference to your emulator's name but to the class in TrinityCreator it gets it's data from.

**User-input values**

`<entry>{Id}</entry>` 

`<entry>` indicates the name of the database column.
`{Id}` indicates that will use the user-input value corresponding with the value binding that conforms to the key Id. 

You can find a list of these value bindings at the bottom of this page.

**Constant values**

`<Attack_Bonus quotes="false">1.123</Attack_Bonus>` 

`Name` indicates (once again) the column name in the database.


`1.123` indicates the value of your constant. This is useful if your emulator requires a value that's not provided by TrinityCreator and the database doesn't provide a default value.

`quotes="false"` indicates that the value should be exported to an SQL query as a numeric value rather than a string. By default quotes is implicitly true - so you only have to add this part value is not a string.

Note about constant strings: They will also be cleaned for escape characters. For example "It's sunny outside" would export just fine.

A string constant would look like this: `<Name>Every Item Has This Name LOL</Name>` 

Constants are distinguishable from user-input values by their lack of `{}`.


## Creating an emulator profile
This is where the boring data-entry work comes in. I'll explain the approach I usually take.
1. **Open your preferred database editor.** I'll use [HeidiSQL](https://www.heidisql.com/). But they're all pretty much the same.

2.*Connect to your world database.** If you're able to use the program at all, you should know where to find the login info.

3. **Time for data entry!**

Start comparing your copied XML profile to the database structure.

- Columns mighthave slightly **different names**, try to find them and rename them in the PROFILE **(never edit the database structure!)**
- Columns might be placed in **different tables**. if you're doing creatures you might look for tables named `creature_template_addon` or `creature_queststarter` -- generaly anything with `creature_xxxx`
- Any values that you can't find should be removed or commented out. Usually they're simply renamed or moved, unless you're on a lower version of WoW.
- You may also have to **add values** that are not listed in your profile but are listed in the database structure. Look at the Value Bindings below to see if the program has a user-input value for them.

If there is no value binding for them, check the database to see if there's a **default value**. This is usually the case since there are many irrelevant or implied values. If this is the case, you don't need to include them in your profile.

And finally:
- **Test often.** 

You will need to restart TrinityCreator when you first create your profile before it shows up.

After that it will load up the profile every time you try to export. So you won't need to restart Trinity Creator every time, just save the profile & export. 

You can simply export empty quests/items/etc (preferably on a world DB you don't care about) and see which errors you get.

You'll usually get useful information from any errors about which columns "don't exist" so you know which columns to look for (or remove if you're feeling lazy)


## Value Bindings
This is a list of value binding keys and the way they're described in the application.

If the meaning of a value is unclear, find the equivalent for your emulator through the [TrinityCore Wiki](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/74663833/World+3.3.5).
Usually the value binding name matches the column name on the wiki

Note that these are not case-sensitive. However I'll be writing them down as they were originally copied from the TrinityCore database.

### TrinityItem
**{EntryId}** Called entry or id depending on the emulator/table

**{Name}**

**{Quote}** also called Description

**{Class}**

**{ItemSubClass}**

**{DisplayId}**

**{Quality}**

**{Binds}** also called bonding

**{MinLevel}** also called RequiredLevel

**{MaxAllowed}** also called maxcount

**{AllowableClass}** outputs the bitmask value

**{AllowableRace}** same here

**{ValueBuy}** in copper

**{ValueSell}** in copper

**{InventoryType}** non-equipable, armor, shield, bag, etc...

**{Material}** outputs the material Id

**{Sheath}**

**{Flags}** Outputs the bitmask value

**{BuyCount}**

**{Stackable}**

**{ContainerSlots}**

**{MinDamage}**

**{MaxDamage}**

**{DamageType}**

dmg_xxxxx may also exist but is not supported by TrinityCreator. This will need to be added manually

**{Delay}** weapon delay in MS

**{MaxDurability}**

**{ItemLevel}**

**{Brmor}**

**{Block}**

**{BagFamily}**

**{socketBonus}**

**{FlagsExtra}** outputs bitmask value

**{StatsCount}**

**{ItemLevel}** 3.3.5a+ item level

### Special Cases (Look at the bottom of this page to understand how these work)

**Gems (Dynamic Data Control)**

`<DDC keyPrefix="socketColor_" valuePrefix="socketContent_">{GemSockets}</DDC>`

This will output tables like so:
socketColor_1, socketContent_1, socketColor_2, ...


**Stats (Dynamic Data Control)**

`<DDC keyPrefix="stat_type" valuePrefix="stat_type">{Stats}</DDC>`

**Resistance (Dynamic Data Control)**

`<DDC type="description" keyPrefix="stat_type" key valuePrefix="stat_type">{Resistances}</DDC>` ??? wat... good night

