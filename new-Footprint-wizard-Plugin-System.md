# new Footprint wizard Plugin System

## use cases

It should be able to:
* load as a plugin into KiCad and be accessed via the "footprint wizard" menu
* executed as a script from the command line
  * support for cmake
* generate footprints/symbols for the use in other scripts
* generate footprints and 3d-models (and schematic symbols in the future)

It has to support:
* various types (bool, int, float, str, lists, enums, 2dpoint, 2dsize, 3dpoint, 3dsize, ...)
* default values, required values
* overrides (name, clearance, courtyard, pad-type,...)
  * dependent on the type of footprint (connector has to follow different rules than smd resistor)

## basic script idea (non-functional)

```python
from kicad.scripting import ScriptingWizard, register_wizard

class ExampleWizard(ScriptingWizard):
    # TODO: located in __init__ or outside?
    name = 'Example Wizard'
    description = 'Example Wizard description'

    def create_parameter_list(self):
        self.register_default_parameter()  # TODO: coutyard, name, ...?

        self.register_parameter('...')  # TODO: category, translations?, validation, defaults

    def build_symbol(self):
        pass  # TODO: how-to pass symbol back (return is probably the cleanest way)

    def build_footprint(self):
        pass

    def build_3d_model(self):
        pass  # TODO: not implemented methods should be automatically be detected and ignored (return None?)


wizard = register_wizard(ExampleWizard)
if __name__ == '__main__':
    wizard.run_as_script()
```

## basic definition file idea (non-functional)

### model specification
```yaml
DIP:
 default:
   name: !fstr 'DIP-{pins}'
   pad_size: [1.8+-0.1mm, 1.8+-0.1mm]
   spacing: 2.54mm
 variants:
 - pins: !iterate [4, 8, 12, 16]  # every iterate variable is used in all possible ways to generate all footprints
   pad_size: [2+-0.1mm, 1.8+-0.1mm]
   
```

### library specification

```yaml
# TODO: allow all things depending on some constraints (match name, size,...)
layers:
- silkreen:
  - layer: 'F.SilkS'
    line_width: 0.15
    line_length_min: 0.4
    text_size: [1, 1]
    text_thickness: 0.12
    pad_clearance: 0.2
    fabrication_offset: 0.11

- outline:
  - layer: 'F.Fab'
    line_width: 0.1
    text_size: [1, 1]
    text_thickness: 0.12
    pin1_marker_length: 1

- courtyard:
  - layer: 'F.CrtYd'
    offset: 0.25  # TODO: dependent on type
    grid: 0.01
    line_width: 0.05

- drawing:
  - layer: 'Dwgs.User'
    line_width: 0.12

- board_edge:
  - layer: 'Edge.Cuts'
    line_width: 0.12

references:
- layer: 'F.SilkS'
  position: 'top'  # top | inside | bottom
  text_size: [1,1]
  text_thickness: 0.15
- layer: 'F.Fab'
  position: 'inside'  # top | inside | bottom
  size:
  - min: [0.25, 0.25]
    max: [1, 1]

values:
- layer: 'F.Fab'
  position: 'bottom'  # top | inside | bottom
  text_size: [1, 1]
  fontwidth: 0.15
```