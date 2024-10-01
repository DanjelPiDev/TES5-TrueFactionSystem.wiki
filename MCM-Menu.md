The MCM menu allows players to manage faction-related keywords on their worn armor and view their current disguise values. The following options are available:

- **Player Information**: View the player's current factions and disguise values.
- **Armor Keyword Settings**: View, add, or remove faction-related keywords from equipped armor.

<p align="center">
    <img src="https://github.com/user-attachments/assets/a804303c-8f54-4ee7-9cac-8742afb3b727" width="400" />
    <img src="https://github.com/user-attachments/assets/67f9d0eb-3e1d-4729-b6d5-d0e2907e7e32" width="400" />
</p>

## Current Development (Goal of version 0.3.0)
The objective of this feature is to allow the user to select a faction (including mod-added factions) and associate a custom keyword with it. For example, if a mod introduces a new faction, the user can choose that faction from a list. When the user selects the faction, the C++ code is triggered to expand the array and create a new custom keyword associated with the selected faction. The user can then add this keyword to a piece of armor, and by wearing that armor, the player becomes recognized as a member of the selected faction (through the disguise mechanic).

This system allows for dynamic interaction with both vanilla and modded factions, enabling the player to blend into different groups by equipping specific armors with faction-specific keywords.

<p align="center">
    <img src="https://github.com/user-attachments/assets/381c5b26-5ff5-4008-8106-88da8267b40e" width="400" />
    <img src="https://github.com/user-attachments/assets/305ccd4a-e6f5-4520-be2d-777dfe103b9e" width="400" />
</p>