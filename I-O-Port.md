# I/O Port

|   | Size | Health | Power | Research Prerequisites | Resource Cost |
| - | ---- | ------ | ------------- | ---------------------- | ------------- |
| <img src="https://github.com/zymex22/Project-RimFactory-Revived/raw/master/Textures/Storage/IO_Port.png?raw=true" width="32" height="32" /> | <div align="center">1x1</div> | <div align="center">100HP</div> | <div align="center">300W</div> | PRF Storage IO | <table frame="box" border="0" cellspacing="0" cellpadding="0"><tr><th>&nbsp;</th><th align="center">Qty</th><th align="left">Name</th></tr><tr><td><img src="https://rimworldwiki.com/images/d/d6/Advanced_component.png" width="16" alt="Component Spacer" /></td><td align="center">1</td><td align="left"><a href="https://rimworldwiki.com/wiki/Advanced_component">Component Spacer</a></td></tr><tr><td><img src="https://github.com/zymex22/Project-RimFactory-Revived/raw/master/Textures/Common/MachineFrameLarge.png?raw=true" width="16" alt="PRF Machine Frame III" /></td><td align="center">1</td><td align="left"><a href="https://github.com/zymex22/Project-RimFactory-Revived/wiki/Construction-and-Crafting-Resources#advanced-machine-frame">PRF Machine Frame III</a></td></tr><tr><td><img src="https://github.com/zymex22/Project-RimFactory-Revived/raw/master/Textures/Common/WeakAICore.png?raw=true" width="16" alt="PRF Electronic Chip I" /></td><td align="center">1</td><td align="left"><a href="https://github.com/zymex22/Project-RimFactory-Revived/wiki/Construction-and-Crafting-Resources#basic-ai-chip">PRF Electronic Chip I</a></td></tr></table> |

An advanced connection port for the Digital Storage Unit. It can be set to input/output from any platform remotely within the map.



## Description
The `I/O Port` is a building that can be used to interact with items stored in a `Digital Storage Unit` _(Including the Remigrated Varint)_ and the the [Archival Storage Unit](https://github.com/zymex22/Project-RimFactory-Revived/wiki/Archival-Storage-Unit).

To use it, it must be linked to a Storage Unit (same map only). _(it may only be linked to one Storage unit at any given time)_

The `I/O Port` supports two modes of operation `Input` and `Output`

## Input Mode
Pawns and machines may use that port to Input any item that is allowed in the Linked Storage.
An Unlimited amount of Pawns and or machines may use an Input Port at the same time.

## Output Mode
In the Output Mode the Port may Output any item stored in the Storage unit.
You can configure the Port to only output a Specific item or a Group of items.

**Note:** Only the item that is currently on top of the port is accessible from that Position.

### Output Settings / Limits
You may set limits on an Output port.
* There is the Option to set a minimum (useful when working with a `Group of items`)
* There is the Option to set a Maximum

### Group of items
While only the Item on top is accessible, there are still cases where it can be useful to allow a group of items.

For example for a Cooking setup you may want Vegetarian and Meat Products. This can be handled with 2 Ports, one for meat and one for Vegetarian.

_Usually it's not important what kind of meat or Vegetarian items is available, you just need some_

## Other Notes
If a Port is placed next to a Nutrient paste dispenser, it may be used as an hopper for it.
This also applies to other mods if they use the Vanilla 
```xml 
<isHopper>true</isHopper>
```
Implementation.