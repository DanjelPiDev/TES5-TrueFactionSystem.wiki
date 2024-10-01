# Welcome to the TES5-TrueFactionSystem wiki!

## Table of Contents

- [Introduction](#introduction)
- [MCM Menu](#mcm-menu)
- [API Documentation](#api-documentation)


## Introduction

The **TrueFactionSystem Mod** adds a dynamic faction disguise system to Skyrim, allowing players to customize how NPCs react based on the armor they wear. The mod leverages Skyrim's keyword system to modify faction alignments, enabling immersive role-playing experiences.

This repository contains the source code for the mod, including C++ code for native SKSE functions and Papyrus scripts to provide the in-game functionality.

## MCM Menu

The MCM menu allows players to manage faction-related keywords on their worn armor and view their current disguise values. The following options are available:

- **Player Information**: View the player's current factions and disguise values.
- **Armor Keyword Settings**: View, add, or remove faction-related keywords from equipped armor.

<center>
    <img src="https://github.com/user-attachments/assets/a37a3ee0-f99c-43bc-94d5-8075453886e6" width="400" />
    <img src="https://github.com/user-attachments/assets/67f9d0eb-3e1d-4729-b6d5-d0e2907e7e32" width="400" />
</center>

## API Documentation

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

#### `GetFactionEditorID`
```cpp
RE::BSFixedString GetFactionEditorID(RE::TESFaction *faction)
```
**Description**: Returns the editor ID of a faction.
