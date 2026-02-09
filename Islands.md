Your island is your home base in Skyblock XYZ. It’s where you build farms, set up machines, invite teammates, and progress through the server’s systems. This section covers everything island-related: creation, progression, upgrades, permissions, travel, and what to do if you need a reset or transfer.

You can open the full island menu at any time using `/ism`. This menu provides quick access to most island features, including settings, team management, upgrades, and useful island commands.

## Contents
- [Island Creation and Types](#island-creation-and-types)
- [Island Levels and Island Top](#island-levels-and-island-top)
- [Island Biomes](#island-biomes)
- [Island Upgrades and Limits](#island-upgrades-and-limits)
- [Island Settings and Permissions](#island-settings-and-permissions)
- [Teams and Island Chat](#teams-and-island-chat)
- [Island Bank](#island-bank)
- [Homes, Warps and Travel](#homes-warps-and-travel)
- [Island Resets, Transfers and Abandoned Islands](#island-resets-transfers-and-abandoned-islands)

## Island Creation and Types

Players can create an island using `/is create`. This command generates a new island and assigns you as the island owner.

Island types only affect your **starting layout and biome**. They do **not** impact long-term progression.

All island types have access to the same:
- Island upgrades
- Generator upgrades
- Island limits
- Island level and Island Top

Choose an island type based on preference or theme. If you are unsure, **Classic** or **Easy** is recommended.

Changing your island type later requires resetting your island.

## Island Levels and Island Top

Island level represents your island’s overall progression and is based on what you have built on your island. It is used to track progression and unlock island-related features, including **biomes**.

### Island level commands

- `/is level` – Calculates and displays your current island level. This command can also be used to recalculate your level if it appears incorrect.
- `/is value` – Opens a searchable menu showing the point values of blocks and items that contribute to island level.
- `/is value hand` – Displays the island level value of the item you are currently holding.

### Island Top

Island Top ranks islands by island level and can be viewed using `/is top`. Only islands belonging to players who have **not entered Prestige** are eligible for Island Top rankings.

## Island Biomes

Island biomes control the visual environment of your island, including grass color and overall appearance.

Biomes are unlocked through **island level progression**. As your island level increases, additional biomes become available. Changing your island biome is done using `/is biome` and **costs in-game money**.

Biome changes affect natural mob spawning and environmental behavior tied to the biome. They do not affect island progression, island level, upgrades, generators, or island limits.

Biome changes can be applied to the entire island or to specific areas, such as selected chunks or a defined range. This can be done through the island menu or directly with commands for more precise control (for example, `/is biomes set <biome> RANGE 2`).

## Island Upgrades and Limits

Island upgrades and limits control how many automation-related blocks and systems your island can use. These limits exist to maintain server performance and fairness.

Island size is controlled by the island border. How your island border expands depends on whether you choose to **Prestige**:
- Players who follow the **Prestige path** start with a smaller island that expands automatically as they progress through Prestige.
- Players who **do not Prestige** start with a larger island and can expand it further by purchasing island size upgrades.

Both paths provide access to the same systems and features, but island size progression is handled differently.

### Island limits

The only island limits in place are **hoppers**, **hopper minecarts**, and **spawners**. There are no limits on other island blocks or builds.

Some limits are **fixed** and cannot be increased:
- **Spawners:** Each island is limited to **100 spawners total**. All spawner types count toward this limit.
- **Hopper Minecarts:** Each island is limited to **25 hopper minecarts**.

Once a fixed limit is reached, additional placement is blocked.

Hopper limits are **rank-based**:
- The base hopper limit starts at **35**
- Hopper limits increase with **paid ranks** and **in-game play ranks**
- Hopper limits apply to all hopper types, including **SkyHoppers**

If your island has multiple members, **all limits are based on the island owner’s ranks**, not individual team members.

### Checking your limits

Your current island limits can be viewed using `/is limits`, which shows active hopper, hopper minecart, and spawner limits. To see how limits increase with ranks, use `/paidranks` or `/playranks`.

If your island limits appear incorrect:
- Run `/is limits recount` to recalculate your island limits
- If you recently ranked up, you may need to **relog** for the new limits to apply

Hitting a limit will prevent additional placement. Removing hoppers, hopper minecarts, or spawners immediately frees space. All limits are enforced per island and determined by the **island owner**.

## Island Settings and Permissions

Island behavior is controlled through the **Island Settings** menu. This system is powerful and flexible, but can be confusing if you do not understand how it is structured.

Island permissions are divided into two main parts: **Protections** and **Settings**.

### Protections

Protections control **what players can do** on your island, based on their role. These settings determine player interactions and are role-specific, and are accessed using the **shield** icon.

Common protection options include:
- Door and button access
- Container access (chests, barrels, etc.)
- Item pickup and drop
- Experience pickup
- Flight permissions

Protections are typically what you want to adjust when a player cannot interact with something on your island.

### Settings

Settings control **how the island behaves**, rather than what individual players can do. These settings apply globally to the island and are accessed using the **redstone comparator** icon.

Common island behavior settings include:
- Phantom spawning
- Natural mob spawning (hostile and passive)
- Creeper explosions
- Block and item stacking behavior

If something is happening on your island that you do not want, it is usually controlled by a setting rather than a protection.

### Managing settings and permission flow

The island owner controls **who is allowed to change island settings** and how those settings affect player permissions.

Within the Island Settings menu:
- The **crafting table** icon controls who can modify island settings
- The **tripwire hook** can be used to lock the island and prevent changes
- The **ingot** icon in the top-right reveals additional settings; clicking it cycles through more advanced options

Island permissions flow **from settings to protections**:
- If a setting disables a feature, protections cannot override it
- Protections only apply if the underlying setting allows the behavior

Because of this, changing settings can affect what players are able to do on your island, even if protections appear to allow it.

### When something does not work

If something on your island is not working as expected:
1. Check **Settings** first to ensure the behavior is enabled
2. Check **Protections** to confirm the player role is allowed
3. Confirm the island is not locked

Most island permission issues are caused by settings, not bugs.

## Teams and Island Chat

Island teams allow multiple players to share a single island. Teams are optional and managed entirely by the island owner. Island upgrades and limits apply to the **entire island** and are based on the **island owner**, even on team islands. Team members do not inherit the owner’s ranks or perks.

### Inviting and managing players

To invite a player to your island team, use `/is team invite <player>`. The invited player must accept using `/is team accept`.

Team management is handled through `/is team`.

By default, team members have limited permissions and cannot invite players or change island settings unless explicitly allowed. To give a team member more responsibility, use `/is team promote <player>`. Permissions gained through promotion are still controlled by island settings and protections.

### Island chat

Island chat can be toggled **only while on your island** using `/is chat`. Messages sent in island chat are **only visible to island team members**.

### Temporary access (Coop)

To give a player temporary access without adding them to your team, use `/is coop <player>`.

Coop access:
- Grants elevated permissions temporarily
- Ends when the island owner logs out
- Does not add the player to the island team

## Island Bank

The island bank stores money shared between all island members. All island members can deposit and withdraw money from the island bank.

To deposit money into the island bank, use `/is bank deposit <amount>`.  
To withdraw money from the island bank, use `/is bank withdraw <amount>`.

## Homes, Warps and Travel

Each player has a default of **1 home**, which can be set on their island. The number of homes you can set increases with your rank.

Island home commands:
- `/sethome` – Set a home
- `/delhome` – Delete a home
- `/is home` – Teleport to your island home

Island warps allow other players to visit your island. To create a public island warp, place a sign at the desired location and write `[Welcome]` on the **top line**.

Public island warps can be viewed using `/is warps`, and you can visit a specific player’s island using `/is warp <player>`.

Visiting an island does not grant build or interaction permissions unless explicitly allowed.

## Island Resets, Transfers and Abandoned Islands

Island resets, transfers, and abandonment are permanent actions and should be used carefully.

Resetting an island permanently deletes the current island, including all builds and placed blocks, and generates a new island. Any items you wish to keep must be removed before resetting.

Island ownership can be transferred to another player using `/is team setowner <player>`. A transfer changes who the island owner is but does not split or duplicate the island.

Islands abandoned for more than a month are subject to removal by staff. 

These options exist to give players flexibility, but they are intended to be used intentionally and with care.