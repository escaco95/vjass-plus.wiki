Welcome to the vJASS+ Wiki

## Writing Comments

`vJASS+` provides `python` style comments.

> Corresponding vJASS feature

```java
// Single line comment
/* Multi
line
comment */
```

> Usage example

```python
# Single line comment
"""
Multi
line
comment
"""
```


## Import Statement

Depending on the size of the map you are developing, your code may become lengthy. <br/>
Use this when you want to distribute your code across multiple files and then include code from those distributed files.


Additionally, the `Import` statement in `vJASS+` can determine whether to load certain files based on the presence of environment variables.

> Corresponding vJASS feature

```java
//! import "path"
```

> Usage example

```
import filepath
import folderpath.*
import folderpath.**
when environmentvariable import path
```

> Detailed explanation

- Only recognizes the `.jp` extension.
- File extensions must be omitted in the `path`.
  - Example) 🚫 `import OtherFile.jp`, 👌 `import OtherFile`
- `environmentvariable` is an additional option appended to the `command line` when executing the `vJASS+ py file`
  - Example without environment variable) `python vjassp.py "MyRPGMap.jp"`
    - In this case, import statements with `when DEBUG` will be ignored
  - Example with environment variable) `python vjassp.py "MyRPGMap.jp" DEBUG REFORGED` 
    - In this case, import statements with `when DEBUG` and `when REFORGED` will be processed
- `.*` Shallow folder import
  - When a path ends with `.*`, imports all `.jp` files in that folder
- `.**` Complete folder import
  - When a path ends with `.**`, imports all `.jp` files in that folder and all subdirectories
  - ⚠️ If you import an excessively large folder, it may take a long time or the conversion may fail
    
## Type Statement

The `type` statement in `vJASS+` defines a new structure (struct). <br/>
However, to prevent increased build time and unintended generation of additional code, the structure functionality is applied very restrictively.

> Corresponding vJASS feature

```
struct MyType extends array
endstruct
```

> Usage example

```
type indexer extends handle
type GameData extends handle
type tick extends integer
```

- If `extends handle`, it is treated as a regular structure that can be `create`d and `destroy`ed
- If `extends integer`, it is treated as an `extends array` type structure that does not generate additional code

## Library, Content(Scope) Statement

The `content` statement for writing code related to content provided in your map. <br/> 
The `library` statement can be used when you want to bundle common functionalities that can be used across your map content.

> Corresponding vJASS feature

```
library MyLib initializer onInit requires Core
    private function onInit takes nothing returns nothing
        call SetupCore()
    endfunction
endlibrary

scope GameLogic initializer onInit
    private function onInit takes nothing returns nothing
        call InitGame()
    endfunction
endscope
```

> Usage example

```
library MyLib:
    uses Core
    init:
        SetupCore()

content GameLogic:
    init:
        InitGame()
```

> Detailed explanation

- Open blocks with library <name>: and close with endlibrary.
- Internal uses statements are automatically added to the requires clause, and init: blocks are automatically added as initializer onInit format initialization functions.
- You can name content or omit the name, and a UUID-based name will be generated.
- init: blocks and function definitions inside blocks are all wrapped into a scope <name> initializer onInit block.

## Native Statement

You can declare external API (native) functions through the `native` statement.

> Corresponding vJASS feature

```
native GetUnitX takes unit whichUnit returns real
```

> Usage example

```
native MyNativeFunc(a, b) -> integer
native NoArgNative()
```

> Detailed explanation

- Format: `native <name>(<parameter list>) -> <return type>`
- If there are no parameters, it is treated as `nothing`, and if there is no return type, it is treated as `nothing`.

## Function Definition Statement

DSL function definitions use Python-style `:` blocks and are converted to vJASS `function`.

> Corresponding vJASS feature

```
private function Sum takes integer a, integer b returns integer
    return a + b
endfunction
```

> Usage example

```
api Sum(a, b) -> integer:
    return a + b

global InitGame():
    call Setup()
```

> Detailed explanation

- Format: `[(api|global) ]<name>(<parameters>) -> <return type>:`
- `api` → converted to `public function`, `global` → converted to `private function`.
- The `return`, function calls, and variable assignments within blocks automatically apply the `call`/`set` prefix.

## Variable Declaration Statement

DSL variable declarations define global (globals) and local variables.

> Corresponding vJASS feature

```
globals
    integer GlobalVar = 5
    real ArrayVar array
endglobals

private function Func() takes nothing returns nothing
    local integer LocalVar
    local constant real ConstLocal = 3.0
endfunction
```

> Usage example

```
integer x
real y = 5.0
boolean *flag = true
api string *name = "John"
```

> Detailed explanation

- Format: `[(api|global) ]<type> [*]<name> [= initial value]`
- Add `*` to make the variable modifiable
- `[...]` array, `{...}` hashtable initialization is automatically handled
- Internal declarations in functions are `local`, external declarations are automatically hoisted to a `globals` block.

## Control Structures

### If/Elseif/Else Statement

> Corresponding vJASS feature

```
if cond then
    // …
elseif cond2 then
    // …
else
    // …
endif
```

> Usage example

```
if x > 0:
    Positive()
elseif x < 0:
    Negative()
else:
    Zero()
```

> Detailed explanation

- `if <condition>:` → `if <condition> then`
- `elseif <condition>:` → `elseif <condition> then`
- `else:` → `else`
- Automatically closes the block with `endif`

### Loop/While/Until Statement

> Corresponding vJASS feature

```
loop
    // infinite loop
endloop

loop
    exitwhen not(x < 10)
    // while x < 10
endloop

loop
    exitwhen done
    // until done
endloop
```

> Usage example

```
loop:
    // infinite loop

while x < 10:
    // condition loop

until done:
    // exit when condition is met
```

> Detailed explanation

- `loop:` → `loop` … `endloop`
- `while <condition>:` → `loop` + `exitwhen not (<condition>)`
- `until <condition>:` → `loop` + `exitwhen <condition>`
- Block closing is automatically handled with `endloop`
