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
geometric.Point1D?   # geometric -> primitives?
geometric.Point2D
geometric.Point3D
geometric.Distance
geometric.Rect
geometric.Line
geometric.Polygon

gal.??                # draw on the canvas

??.Net

plugin.Manager       # register plugins
plugin.gui.Dialog    # create wx dialogs

tool.??     # run tools, register tools?

io.Import   # whole projects
io.Export   # whole projects
io.Utils    # read/write KiCad config files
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

??.Layer

io.Import
io.Export
io.Plot    # merge with export?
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

io.Import
io.Export
io.Plot    # merge with export?

utils.??   # helpers for footprint/board generation (like in KicadModTree)
```

## Util

```
scripting.Argparse  # import data from .yml files, footprint wizard,...
scripting.Parameter # defines a specified datavalue (measurement,... imported from file or wizard)
```
