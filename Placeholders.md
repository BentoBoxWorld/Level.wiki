
#### Level Placeholder
%Level_[gamemode]-island-level% - the player's level

#### Top Ten Placeholders
%Level_[gamemode]-island-level-top-value-x% where x is a number between 1 and 10
%Level_[gamemode]-island-level-top-name-x% where x is a number between 1 and 10

If the top ten is less than 10 players then the placeholder will return an empty string.

Notice: if using EssentialsChat replace % with {}
Example: {Level_[gamemode]-island-level}

#### Currently there are 3 GameModes:
- bskyblock
- acidisland
- caveblock 

### Example:

Getting Top 10 players in BSkyBlock:
1. `%Level_bskyblock-island-level-top-name-10% with island level: %Level_bskyblock-island-level-top-value-10% `
2. `%Level_bskyblock-island-level-top-name-9% with island level: %Level_bskyblock-island-level-top-value-9% `
3. `%Level_bskyblock-island-level-top-name-8% with island level: %Level_bskyblock-island-level-top-value-8% `
4. `%Level_bskyblock-island-level-top-name-7% with island level: %Level_bskyblock-island-level-top-value-7% `
5. `%Level_bskyblock-island-level-top-name-6% with island level: %Level_bskyblock-island-level-top-value-6% `
6. `%Level_bskyblock-island-level-top-name-5% with island level: %Level_bskyblock-island-level-top-value-5% `
7. `%Level_bskyblock-island-level-top-name-4% with island level: %Level_bskyblock-island-level-top-value-4% `
8. `%Level_bskyblock-island-level-top-name-3% with island level: %Level_bskyblock-island-level-top-value-3% `
9. `%Level_bskyblock-island-level-top-name-2% with island level: %Level_bskyblock-island-level-top-value-2% `
10. `%Level_bskyblock-island-level-top-name-1% with island level: %Level_bskyblock-island-level-top-value-1%` 

Source: https://github.com/BentoBoxWorld/BentoBox/issues/322#issuecomment-460144445
