## Querying
*SketchyBar* can be queried for information about a number of things.
### Bar Properties
Information about the bar can be queried via:
```bash
sketchybar -m --query bar
```
The output is a json structure containing relevant information about the configuration settings of the bar.
### Item Properties
Information about an item can be queried via:
```bash
sketchybar -m --query item <name>
```
Additional valid syntax on HEAD (above still works):
```bash
sketchybar -m --query <name>
```
The output is a json structure containing relevant information about the configuration of the item.
### Default Properties
Information about the current defaults.
```bash
sketchybar -m --query defaults
```
### Event Properties
Information about the events.
```bash
sketchybar -m --query events
```
