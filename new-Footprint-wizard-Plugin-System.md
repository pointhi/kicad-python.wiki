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
 - pins: 4
   pad_size: [2+-0.1mm, 1.8+-0.1mm]
   
```

### library specification
```yaml
KLC3:
 courtyard: !override 0.25mm  # without !override, value simply serves as default
# TODO: allow all things depending on some constraints (match name, size,...)
```