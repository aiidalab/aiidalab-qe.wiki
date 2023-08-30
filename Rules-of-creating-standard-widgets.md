## Motivation

Goals are:
- Less error-prone when using widgets. 
- Easy to develop widgets without using too many advanced traitlets features.
- Easy to write unit tests for widgets.

## Rules

### When to define a new widget

It is not obvious when to just use the basic widgets from `ipywidgets` or create a new widget class with more flexible in interacting with other widgets.
Rule-1: When a widget (e.g `w-A`) always appears with another (`w-B`), and need to interact with widgets from other widget (`w-C`). Then bind widgets `w-A` and `w-B` into a big one. 
Rule-2: If a widget value is dependent on an outside value to initialize and change, use a new widget to describe such dependency. For example, the kpoint settings although only has one value to change, its value depend on protocol value. Then making it a widget can add flexible logic to set its value based on the changes of protocol.
Rule-3: If a widget value need to reset, create a class and define a dedicated `reset` function to not only reset the widget value, but also the traitlet values if it has.

These three rules make it looks like for all widget, there is need to create a widget class for it. Here is an example of when it is not necessary. 


### When to use `dlink`

### When to define traitlets interfaces

## Example(s)