# Operators

Operators are displayed as buttons in the GUI,
and a custom function that you define will be run when it is clicked.

Detailed description of all options are at the bottom.

## Creating Your Own Operator

To create an operator, we need to create a new class that
extends from the pre-defined `vpy` Operator type:

``` python
import vpy


class EXAMPLE_OT_MyOperator(vpy.types.Operator):
    ...
```

Our recommended way of naming your Operator class is in the format `GROUP_OT_SpecificFunction`.
For example, if you are writing a script to add text, and this operator adds large text,
you would name your operator `TEXT_OT_AddLargeText`.

After creating your own Operator class, we need to define some variables inside of it:

``` python
import vpy


class EXAMPLE_OT_MyOperator(vpy.types.Operator):
    label = "My Operator"
    description = "An example operator."
    idname = "example.my_operator"

    def execute(self, context: vpy.types.Context, *args, **kwargs):
        print("You have run my operator!")
        return "FINISHED"
```

* `label`: The text that will show up when you display this operator in the GUI.
* `description`: A description of what this operator does.
* `idname`: A path in the form `group.name`, which must be unique. This will be added to the submodule `vpy.ops`.
    For example, if you set your idname to `example.my_operator`, you can access your operator with `vpy.ops.example.my_operator`.
* `execute(self, context, *args, **kwargs)`: This is the function that will run when the user clicks on your operator.

Last, we need to register this class, which is telling `vpy` that we want to add this class into the module.

``` python
import vpy


class EXAMPLE_OT_MyOperator(vpy.types.Operator):
    label = "My Operator"
    description = "An example operator."
    idname = "example.my_operator"

    def execute(self, context: vpy.types.Context, *args, **kwargs):
        print("You have run my operator!")
        return "FINISHED"


def register():
    vpy.utils.register_class(EXAMPLE_OT_MyOperator)
```

The `register_class` function will add the operator to `vpy.ops`.

## Detailed Documentation