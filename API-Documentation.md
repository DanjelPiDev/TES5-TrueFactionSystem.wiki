## Currently only for the **development** branch

The mod provides several native functions for other modders and developers to extend or customize the faction system. Below is a short description of each available function:

### Native Functions

To use this functions inside Papyrus, just write under your Scriptname YourScriptName extends YourClassYouWantToExtend
```Papyrus
Import npeTFS_NativeFunctions
```

#### `AddKeywordToArmor`

```cpp
bool AddKeywordToArmor(RE::TESObjectARMO* armor, RE::BGSKeyword* keyword)
```
**Description**: Adds a specified keyword to the provided armor. This allows the armor to be associated with a faction.

#### `RemoveKeywordFromArmor`
```cpp
bool RemoveKeywordFromArmor(RE::TESObjectARMO* armor, RE::BGSKeyword* keyword)
```
**Description**: Removes a specified keyword from the provided armor.

#### `GetKeywordByEditorID`
```cpp
RE::BGSKeyword* GetKeywordByEditorID(RE::BSFixedString keywordName)
```
**Description**: Retrieves a keyword by its editor ID, allowing mods to dynamically manipulate faction-related keywords.

#### `GetFactionsForActor`
```cpp
std::vector<RE::TESFaction *> GetFactionsForActor(RE::Actor *actor)
```
**Description**: Returns a list of factions the actor is currently part of.

#### `GetDisguiseValueForFaction`
```cpp
float GetDisguiseValueForFaction(RE::TESFaction *faction)
```
**Description**: Retrieves the player's current disguise value for a specific faction

#### `GetDisguiseBonusValueForFaction`
```cpp
float GetDisguiseBonusValueForFaction(RE::TESFaction *faction)
```
**Description**: Retrieves the player's current bonus disguise value for a specific faction

#### `GetFactionEditorID`
```cpp
RE::BSFixedString GetFactionEditorID(RE::TESFaction *faction)
```
**Description**: Returns the editor ID of a faction.

#### `HandleAddFactionFromMCM`
```cpp
RE::BGSKeyword* HandleAddFactionFromMCM(RE::TESFaction* faction)
```
**Description**: Adds a faction to the disguise system and assigns a predefined keyword to the faction from the MCM menu. The function returns the assigned keyword if successful.

#### `GetAllFactions`
```cpp
std::vector<RE::TESFaction*> GetAllFactions()
```
**Description**: Returns a vector containing all factions in the game. This function is used to populate the list of available factions.