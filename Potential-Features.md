# Potential Features
Because feature roadmaps will be kept brief for the sake of frequent releases, many ideas will reside in a backlog of potential features. These features are not confirmed to be in production, nor even scheduled for production unless stated otherwise in a feature roadmap. Each of these features serves as a brief proposal to be considered when creating new roadmaps.

## RPG Features

### Party System
By providing additional menus and logic to transition Actors between the roles of player and NPC, the player could maintain a party of allies. A dormant member of the party would be loaded like any other NPC. An active member of the party would be loaded alongside the player's character by the HoloDeck. New AI would need to be written in order for these NPCs to maintain proximity to the player.

### Character Selection
Building on the Party System, the player could be provided the option to switch between characters in their party. This would enable the player to perform the full range of actions by building a party of specialized characters rather than maintaining one omni-capable character.

## Multiplayer Features


### Cooperative local multiplayer
Utilizing existing controller support, a second player could join a coop game, albeit they would be limited to moving within the area currently loaded around the first player. This would require the holodeck to either ignore player 2's attempts to leave the loaded area, or to teleport the other player out of areas that are about to become dormant. An additional menu to select players and their input devices(in case player 1 and 2 both use controllers) before starting the game may be necessary.

### Independent exploration
The HoloDeck can be expanded such that each player is assigned a separate HoloDeck which loads only dormant cells. Some particular situations can be explained.

If player 1 attempts to enter an interior cell already loaded by player 2's HoloDeck, 1 will be teleported to the appropriate spawn point and their HoloDeck will remain idle. If 1 leaves, their HoloDeck will simply load the destination cell and teleport 1 to the appropriate spawnpoint. If 2 leaves this interior, their HoloDeck will delegate this cell to 1's HoloDeck before loading its destination and teleporting 2 to the appropriate spawnpoint.

Player 1's HoloDeck shifts to overlap its grid with the grid of player 2's HoloDeck. 1's HoloDeck loads the dormant cells and positions itself so that both grids of cells are contiguous. If 1 moves away, it will simply save and destroy the cells that it has loaded, ignoring those 2's HoloDeck is managing. If 2 moves away, the cells that are being used by 1's HoloDeck will be transferred to its control and then ignored by 2's HoloDeck thereafter. 

Combined, this allows two players to explore the world without maximum distance. This feature enables the simultaneous traversal of two paths in a dungeon and the ability for two players to attack a target from multiple angles simultaneously.

### Multiple Displays
By investigating Unity3D's coverage of multiple displays, the Session could be altered such that player 1 and player 2 each occupy their own screen. This feature would enhance local multiplayer by extending screen size for each player whilst allowing player 1 and 2 to turn their displays and remove the potential for "screen peeking", an issue present in traditional split-screen multiplayer. The feature would only be applicable to users with multiple displays, however(A relatively small demographic).
