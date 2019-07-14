# Resources

https://github.com/swig/swig/issues/805

# Basic structure

```
kicad          # main package
|- common      # common stuff (geometry)
|- eeschema    # schematic and symbols
|- pcbnew      # board and footprints
|- util        # scripting, wizard,... (stuff not directly depending on c++ code?)
```