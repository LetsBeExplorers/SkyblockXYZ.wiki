SkyHoppers are the core automation system on Skyblock XYZ. They collect dropped items from a configurable 3D area and route them wirelessly to linked containers, replacing long vanilla hopper chains with a single configurable block.

## Contents

- [What SkyHoppers Are](#what-skyhoppers-are)
- [How SkyHoppers Work](#how-skyhoppers-work)
- [Vanilla Hoppers vs SkyHoppers](#vanilla-hoppers-vs-skyhoppers)
- [SkyHopper GUI Overview](#skyhopper-gui-overview)
- [SkyHopper Upgrades](#skyhopper-upgrades)
- [Filters and Item Routing](#filters-and-item-routing)
- [Connecting Containers and Storage Order](#connecting-containers-and-storage-order)
- [Usage Tips](#usage-tips)
- [Common Mistakes and Fixes](#common-mistakes-and-fixes)

## What SkyHoppers Are

A SkyHopper is an upgradeable hopper designed to function as a centralized item collection and routing system. It collects dropped item entities from a configurable 3D area, stores them internally, and transfers them wirelessly to linked containers based on filtering and priority rules.

Unlike vanilla hoppers, which rely on physical chains to move items between blocks, a SkyHopper separates collection from storage. One block can pull items from a defined cubic area and distribute them across multiple containers without requiring direct block-to-block connections.

SkyHoppers are configurable and intended for high-throughput farms, generators, and storage networks where traditional hopper setups would be inefficient, complex, or lag-heavy.

## How SkyHoppers Work

SkyHoppers handle items in two steps: suction and transfer. Items are first pulled into the hopper, then sent to linked containers.

### Suction

Suction pulls dropped items within a cubic range measured outward from the hopper block on the X, Y, and Z axes. A range value of N means the hopper checks N blocks in every direction.

- Range 0 behaves like a vanilla hopper  
- Range 1 (default) covers a 3x3x3 area  
- Range 8 (maximum) covers a 17x17x17 area  

When suction runs, items within range are moved into the hopper’s internal inventory. Suction Speed controls how often this happens, and Suction Amount controls how many items are pulled each time. The hopper only works while its chunk is loaded.

### Transfer

After items are inside the hopper, transfer attempts to send them to linked containers. Transfer Speed controls how often this happens, and Transfer Amount controls how many items are sent at once.

If a container cannot accept an item (because of filters or no space), the hopper tries the next valid container. If no linked container accepts the item, it stays inside the hopper until space becomes available.

## Vanilla Hoppers vs SkyHoppers

Vanilla hoppers move items between directly connected blocks and only pull from the block above them. Large systems require long physical hopper chains.

SkyHoppers collect dropped items from a configurable 3D area and route them wirelessly to linked containers using filters and priority rules. They separate item collection from storage, allowing large farms and routing systems without physical hopper lines.

## SkyHopper GUI Overview

All SkyHopper settings are managed through the Settings interface. The interface controls five systems:

**Hopper State** – Enables or disables suction and transfer. Settings remain saved when disabled.

**Upgrades** – Purchase and adjust Range, Suction Speed, Suction Amount, Transfer Speed, Transfer Amount, and Container Count. Purchased levels are permanent, but active values can be reduced.

**Incoming Filter** – Controls what items may enter during suction. Supports Whitelist, Blacklist, Destroy, and None.

**Containers** – Link or unlink containers, rename them, set priority, and configure per-container filters.

**Members** – Owner controls who may access and modify the hopper.

An optional visual mode can display the suction range and linked container locations.

## SkyHopper Upgrades

Each upgrade category is purchased independently.

| Upgrade          | Default       | Maximum      | Description |
|------------------|--------------|--------------|-------------|
| Range            | 1            | 8            | Blocks outward in every direction for suction |
| Suction Speed    | 10 seconds   | 0.5 seconds  | How often suction runs |
| Suction Amount   | 1 item       | 64 items     | Items pulled per suction cycle |
| Transfer Speed   | 10 seconds   | 0.5 seconds  | How often items are sent to containers |
| Transfer Amount  | 1 item       | 64 items     | Items sent per transfer cycle |
| Containers       | 1            | 32           | Number of linkable containers |

Fully upgrading all categories costs approximately $1,000,000. Purchased levels are permanent, but active values can be lowered in the GUI.

## Filters and Item Routing

SkyHoppers use two filtering layers: a global Incoming Filter and per-container outgoing filters.

The Incoming Filter controls what items may enter during suction. Modes:
- **Whitelist** – only selected items enter
- **Blacklist** – all except selected items enter
- **Destroy** – selected items are deleted instead of entering
- **None** – all items enter

If blocked here, the item never enters the hopper.

Each linked container has its own outgoing filter. This filter controls what items that specific container is allowed to receive during transfer and supports the same modes.

During transfer, containers are evaluated in priority order. If an item passes a container’s filter and space is available, it is inserted. If no container accepts the item, it remains inside the hopper.

Filters and container links persist when the hopper is broken and picked up.

## Connecting Containers and Storage Order

SkyHoppers can link to chests, hoppers, other SkyHoppers, auto crafters, and any stationary inventory block. Containers are linked manually through the GUI and stored by their exact world coordinates. The hopper will attempt to insert items into whatever inventory block exists at each linked location. If a container is removed, transfer to that location will fail until a valid inventory is placed there again. Placing a new container at the same location restores transfer automatically.

Container limits:
- Default: 1
- Maximum: 32
- No distance limit (container chunk must be loaded)

Each linked container has a priority value that determines the order in which containers are evaluated during transfer.

During each transfer attempt:
- Containers are checked from highest priority to lowest.
- If priorities are equal, containers are checked in the order they were linked.
- If a container cannot accept the item (full or filtered), the hopper continues to the next container.
- If no container accepts the item, it remains inside the hopper.

This predictable evaluation order allows structured routing such as primary storage, overflow storage, and dedicated processing inputs.

## Usage Tips

- Match suction speed to transfer speed to prevent internal buildup.
- Use higher priority containers for primary storage and lower priority for overflow.
- Avoid using maximum range unless necessary to reduce unnecessary item scans.
- Name linked containers in the GUI to keep large routing systems organized.
- Remember that filters and links persist when the hopper is picked up.

## Common Mistakes and Fixes

_My hopper is not picking up items:_
- Range set too low or 0  
- Items outside configured range  
- Incoming filter blocking items  
- Chunk not loaded  

_My hopper is not moving items:_
- No linked containers  
- All containers full  
- Per-container filters blocking item  
- Transfer speed too low  
- No valid inventory at linked location

_My hopper is always backing up:_
- Suction faster than transfer  
- No container accepts the item  
- Priority misconfigured
- Many picked up items have no container

_I can’t find my items:_
- Check the hopper’s internal inventory.
- Check higher priority containers first.
- Verify per-container filters are not routing items elsewhere.
- Confirm items are not being destroyed by a Destroy filter.
- Make sure the hopper’s chunk is loaded.

_My hopper isn't working or is acting weird after I moved it:_
- Filters and container links persist when picked up  