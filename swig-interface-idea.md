# Resources

https://github.com/swig/swig/issues/805

# Basic structure

```
kicad          # main package
|- common.py      # common stuff (geometry, colors, project handling?)
|- eeschema.py    # schematic and symbols
|- pcbnew.py      # board and footprints
|- util.py        # scripting, wizard,... (stuff not directly depending on c++ code?)
```

## Common

```python
(abstract) EdaItem

```

## Eeschema

```
```

## Pcbnew

```python

(abstract) BoardItem extends EdaItem # base class of board items, required?

Board extends BoardItem          # representation of a pcb-board
|- __init__()                    # create new board
|- (static) from_editor()        # get board from editor
|- (static) from_file(file)      # load board from file
|- (static) to_file(file)        # store board to file

items.Dimensions extends BoardItem     # representation of a dimension item

(abstract) items.Drawsegment extends BoardItem

items.Arc extends Drawsegment

items.Circle extends Drawsegment

items.Line extends Drawsegment

items.Polygon extends Drawsegment

```


## Util

```
```
