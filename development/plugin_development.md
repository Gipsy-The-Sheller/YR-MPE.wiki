# Plugin development

> **Status:** historical overview. The maintained contract for new plugins
> and the old-plugin refactor is
> [`docs/plugin-development-standard.md`](../../docs/plugin-development-standard.md).
> This page does not override that standard.

## 1. Composition of a plugin

YR-MPE is developed on PyQt5 ecosystem. Plugins are developed with PyQt. A plugin itself is a `QWidget` class (can also be `QMainWindow` or `QDialog` or inherit from other plugins, etc.) and an entry point (a class with a `run()` function returning a plugin object). Therefore, a plugin can be constructed as:

```Python
class Plugin(QWidget):
    xxxxxx

class PluginEntry:
    def run(self):
        return Plugin()
```

or 

```Python
class Plugin(QWidget):
    xxxxxx
    def run(self):
        return self
```

The example below is a plugin printing "Hello, world!" to its Qt widget:

```Python
from PyQt5.QWidgets import QVBoxLayout, QLabel
class HelloPlugin(QWidget):
    def __init__():
        super().init()
        layout = QVBoxLayout()
        self.setLayout(layout)
        layout.addWidget(QLabel("Hello, World!"))
    
    def run(self):
        return self

```

## 2. Plugin configuration

Plugins can be added by configuring in `plugins` list in `settings.json` like:

```json
    {
      "name": "IcyTree",
      "version": "0.1.0",
      "author": "YR-MPE",
      "description": "A QWebEngine-based phylogenetic tree viewer using IcyTree.",
      "category": "Phylogeny",
      "placement": {
        "path": "YR_MPE/Phylogeny",
        "priority": 1,
        "favicon": "YR_MPE/icons/software/icytree.svg"
      },
      "entry_point": "YR_MPE.icytree:IcyTreePluginEntry",
      "runtime": {
        "type": "polypyplug",
        "dependencies": []
      }
    }
```

Required Attributes:

|||
|:--|:--|
|name|plugin name|
|placement|the placement coonfiguration in host|
|entry_point|plugin entrypoint|
|runtime|plugin type (must be `polypyplug`)|


## 3. Use default templates to create a new plugin

YR-MPE provides default UI and processing thread templates in `YR_MPE/templates` directory. The `BasePlugin` (from `.template.base_plugin_ui`) and `BaseProcessThread` (from `.template.base_plugin_thread`) provides a framework to create packaging for algorithm tools (like `MAFFT`, `IQ-Tree 3` or other tools packaged in `YR-MPE`). `BasePlugin` provides pre-defined 4 tabulars (`Input & parameters`, `Output preview`, `Console`, `Citation`). Inherit the templates to use them:

```Python
from ..templates.base_plugin_ui import BasePlugin
from PyQt5.QtWidgets import QVBoxLayout, QLabel

class HelloPluginUI(BasePlugin):
    def __init__(self, parent=None):
        super().__init__(parent)

    def setup_input_tab(self):
        layout = QVBoxLayout()
        self.input_tab.setLayout(layout)
        for i, color in zip(range(100, 30, -12), 
                            ["#4CAF50", "#8BC34A",
                             "#CDDC39", "#FFEB3B",
                             "#FFC107"]):
            label = QLabel("Hello, MPE!")
            label.setStyleSheet(f"""font-size: {i}px; 
                                font-weight: bold; 
                                color: {color};""")
            layout.addWidget(label)
    def run(self):
        return self
```

Attributes:

|Variable|Type|Function|Description|
|:--|:--|:--|:--|
|-|-|`init_plugin_info()`|metadata settings for a plugin|
|`plugin_name`|`str`|`init_plugin_info()`|name for a plugin|
|`tool_name`|`str`|`init_plugin_info()`|name of the algorithm tool used in the plugin|
|`citation`|`list[str]`|`init_plugin_info()`|citations for the tools|
|`input_types`|`dict(str:list[str])`|`init_plugin_info()`|input types and their alias|
|`output_types`|`dict(str:list[str])`|`init_plugin_info()`|outnput types and their alias|
|-|-|`setup_input_tab()`|input & parameters tab UI layout|
|-|-|`setup_output_tab()`|output preview tab UI layout|
|-|-|`setup_console_tab()`|console tab UI layout|
|-|-|`setup_citation_tab()`|citation tab UI layout|
|-|-|`run_analysis()`|Logic to launch the tool|
|-|-|`stop_analysis()`|Logic to stop the tool|

## 4. Embed your own PyQt software into YR-MPE

YR-MPE can use any PyQt software as its plugin. Therefore you may embed any PyQt script created on your own (pre-packaged into class `SoftWare` inheriting `QWidget` in example) into YR_MPE like:

```python
class SoftWare(QWidget):
    # Software implement

class Entry:
    def run(self):
        return SoftWare()
```

or just simply add a function `run(self)` that returns `self` in your software class.