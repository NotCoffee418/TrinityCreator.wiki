# Introduction
Since v1.1 you're able to (relatively) easily add support for emulators which are not supported by default, rather than having to rely on me to maybe eventually make them.

This program has a lot of dodgy code because I used it as an educational project where I tested new programming techniques I was learning at the time and underestimated the amount of data entry involved. So pre-v1.1 it was near impossible to figure out how to create a hard-coded profile unless you're me.

Now with XML profiles, it is still rather time consuming but at least this program doesn't become obsolete after a few years like every other emu creator tool.

# Before you get started
* Use Google. Maybe someone else has already shared a profile for your emulator & version.
* If you have a working profile, please feel free to add it to this project and help others as well.


# Getting started
### Open the Trinity Creator installation directory
This is usually "C:\Program Files (x86)\Trinity Creator" unless you chose another location.


### Open the "Profiles" directory
If you don't see a profiles directory, make sure you're on TrinityCreator v1.1 or newer.
You may have to [update manually](https://github.com/Nadromar/TrinityCreator/releases).


### Copy a profile or create a new one
**IMPORTANT: Do not edit an original profile without copying it first as any TrinityCreator update will likely overwrite your changes.**

Instead it's recommended that you copy an original profile and edit that instead, since so many emulators are forks of forks of the original Mangos.

* **Copy a profile:** Choose a profile that matches your WoW version - since again, this will most closely match the emulator you want to support.

* **Rename it:** Once you've copied the profile, rename the file to "Custom_EmulatorName_112.xml" or something similar.
It's recommended to add Custom since otherwise there's a chance I may release a profile with the same name that overwrites it. We obviously don't want that.


Alternatively you can create your own profile with and set the value bindings yourself from scratch with the information below.

# Understanding how a profile works
All profiles should conform to the following structure:
### Profile Structure
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- More info: https://github.com/Nadromar/TrinityCreator/wiki/Adding-Emulator-Support -->
<TrinityCreatorProfile EmulatorName="TrinityCore" DatabaseVersionIdentifier="3.3.5a-64">
	<TrinityItem>
		<Table Name="creature_template">
			<entry>{Id}</entry>
			<Attack_Bonus quotes="false">1.123</Attack_Bonus>
			...
		</Table>
		<Table Name="creature_template_addon">
			<entry>{Id}</entry>
			...
		</Table>
	</TrinityItem>
	<TrinityQuest>
		<Table Name="quest_template">
			<entry>{Id}</entry>
			...
		</Table>
		...
	</TrinityQuest>
	<TrinityCreature>
		...
	</TrinityCreature>
	<TrinityLoot>
		...
	</TrinityLoot>
	<TrinityVendor>
		...
	</TrinityVendor>
	...
</TrinityCreatorProfile>
```

### Structure Meaning
Let's look at the first lines of that to determine what these mean.

**Profile Info**

`<TrinityCreatorProfile EmulatorName="TrinityCore" DatabaseVersionIdentifier="3.3.5a-64">`

This defines the XML file as an emulator profile.
`EmulatorName` and `DatabaseVersionIdentifier` are displayed in the application so you (or another user) know what the profile is for.

Duplicate names and DB versions are fine since the application selects the profile based on file name, however, not recommended for obvious reasons.

**Creator Tab**

`<TrinityItem>` indicates that it will use information from the Item Creator tab.

You don't have to support all the tabs. If a tab is not supported, the user will simply receive an error explaining that this is not implemented yet.

**Database Table**

`<Table Name="creature_template">`

`Table` indicates that all child values will be exported to the database table with `Name`.

You can have multiple `Table`s as this is required for some values on some emulators, but it's not required.

**User-input values**

`<entry>{Id}</entry>` 

`<entry>` indicates the name of the database column.
`{Id}` indicates that will use the user-input value corresponding with the value binding that conforms to the key Id. 

You can find a list of these value bindings below.

**Constant values**

`<Attack_Bonus quotes="false">1.123</Attack_Bonus>` 

`Name` indicates (once again) the column name in the database.

`quotes="false"` indicates that the value should be exported to an SQL query as a numeric value rather than a string. By default quotes is implicitly true - so you only have to add this part value is not a string.

`1.123` indicates the value of your constant. This is useful if your emulator requires a value that's not provided by TrinityCreator and the database doesn't provide a default value.

A string constant would look like this: `<Name>Every Item Has This Name LOL</Name>` 

Constants are distinguishable from user-input values by their lack of `{}`.


# Creating an emulator profile
This is where the boring data-entry work comes in. I'll explain the approach I usually take.
1. **Open your preferred database editor.** For this tutorial I'll be using [HeidiSQL](https://www.heidisql.com/). But they're all pretty much the same.

2.*Connect to your world database.** If you're able to use the program at all, you should know where to find the login info.

3. **Time for data entry!**

Start comparing your copied XML profile to the database structure.

- Sometimes columns will have slightly **different names,** try to find them and rename them in the PROFILE **(never edit the database structure!)**
- Sometimes values will are moved to **different tables**. if you're doing creatures you might look for tables named `creature_template_addon` or `creature_queststarter` -- generaly anything with `creature_xxxx`
- Any values that don't exist should be removed (though usually they're simply renamed or moved, unless you're on a lower version of WoW)
- You may also have to **add values** that are not listed in your profile but are listed in the database structure. Look at the Value Bindings below to see if the program has a user-input value for them.

If there is no value binding for them, check the database to see if there's a **default value**. This is usually the case since there are many irrelevant or implied values.

And finally:
- **Test often.** 

You will need to restart TrinityCreator when you first create your profile before it shows up.

After that it will reload every time you try to export. So you won't need to restart Trinity Creator every time. 

You can simply export empty quests/items/etc (preferably on a world DB you don't care about) and see which errors you get.

You'll usually get useful information from any errors about which columns "don't exist" so you know which columns to look for (or remove if you're feeling lazy)


# Value Bindings
This is a list of value binding keys and the way they're described in the application.
