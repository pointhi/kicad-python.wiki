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

```
geometric.Point1D?
geometric.Point2D
geometric.Point3D
geometric.Distance
geometric.Rect
geometric.Line
geometric.Polygon

gal.??                # draw on the canvas

plugin.Register
plugin.gui.Dialog
```

## Eeschema

```
Schematic
Sheet
Symbol

item.Arc
item.Bus
item.Circle

item.Graphic
item.Line
item.Pin
item.Polygon
item.Text
item.Track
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
??.Net     # move to commons

io.Import
io.Export
io.Plot
```

## Util

```
```
