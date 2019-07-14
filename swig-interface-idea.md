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
geometric.Point1D?
geometric.Point2D
geometric.Point3D
geometric.Distance
geometric.Rect
geometric.Line
geometric.Polygon
```

## Eeschema

```
```

## Pcbnew

```
Board
Footprint

item.Arc
item.Circle
item.Dimensions
item.Line
item.Pad
item.Polygon
item.Text
item.Track
item.Via
item.Zone

??.Layer
??.Net

io.Import
io.Export
io.Plot
```

```
Board extends BoardItem          # representation of a pcb-board
|- __init__()                    # create new board
|- (static) from_editor()        # get board from editor
|- (static) from_file(file)      # load board from file
|- (static) to_file(file)        # store board to file
```


## Util

```
```
