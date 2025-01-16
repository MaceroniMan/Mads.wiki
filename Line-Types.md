## Navigation

- [[#Comments]]
- [[#Scene Definitions]]
- [[#Scene References]]
- [[#Interaction Definitions]]
- [[#Fields]]
- [[#Dialogue Lines]]
- [[#Standard Option]]
- [[#Ad-Hoc Option]]

## Comments

Single line comments can start anywhere in a line using the `//` syntax.
Multi line comments can only start and end at the start of a line using the `//~` syntax.

## Scene Definitions

A scene definition is what is used to create a scene and keep track of it throughout the game.
It also marks the start of a **scene block**, with each scene block ending only on another scene definition or the end of the file.

### Syntax
A scene definition is defined on the lowest level of indentation as `[<primary-scene>.<secondary-scene>]`.
This will also create a [[Core#Reference Ids|reference id]].

For example:
```javascript
[foo.bar]
```

Will compile to:
``` json
{
  "foo" : {
    "bar" : {
      ... more content here to come
    }
  }
}
```

Each entire scene definition **must** be unique, but multiple secondary scenes can be used per `primary-scene`.

### Naming Conventions
Both the `primary-scene` and the `scene` can contain multiple words, but these should be separated by a dash (`-`) *not* a space.
No other periods should be used anywhere else in the scene definition.

## Scene References

Is is possible to have multiple scenes refer to the same scene.
This may be useful in text based games where the scene is the room, and the NPC and their scene should exist in multiple rooms.
It **does not** mark the start of a [[#Scene Definitions|scene block]], however it will end one.

### Syntax
A scene reference is defined on the lowest level of indentation as `[<primary-scene>.<secondary-scene>] → <full-reference-id>` .
This will **not** create a [[Core#Reference Ids|reference id]].

If full references are not supported (in the Mads config), then both the `primary-scenes` must be the same. 
For example, this would raise an error (if full reference ids are disabled)
```javascript
[foo.bar] → [bar.foo]
[bar.foo]
  ... other content here
```
While this would not
```javascript
[foo.bar] → [foo.foo] // note how the primary-scene has changed
[foo.foo]             // to mirror this one
  ... other content here
```

### Naming Conventions
Same as Scene Definitions.

## Interaction Definitions

Next is interaction definitions. A interaction definition has roughly the same syntax as a scene definition, except it appears inside of a [[#Scene Definitions|scene block]].
It also marks the start of a **interaction block**, with each interaction block ending only on another interaction definitions or the end of the file.
This is typically where a dialogue would start
### Syntax
A interaction definition will appear inside of a [[#Scene Definitions|scene block]] with the syntax of `[<interaction-name>]`.

For example:
```javascript
[foo.bar]
  [start]
```

Will compile to:
``` json
{
  "foo" : {
    "bar" : {
      "interactions" : {
        "start" : {
          ... more content here to come
        }
      }
    }
  }
}
```

Each interaction definition **must** only exist once **per scene**.

### Naming Conventions
A interaction definition is a 1 to 3 word id with each word separated by a dash (-).
Periods should *not* be used in these interaction definitions.

## Fields

Fields, also known as data fields, is how metadata is added.
A field can appear inside either a **[[#Interaction Definitions|interaction block]]** or a **[[#Scene Definitions|scene block]]**.
### Syntax
The base syntax for a field is `* <key>: <value> {<optional-conditional>}`
It should be noted that the `key` cannot be the special name of "`interactions`".

**Note:** The value (for all the types) can either be a `"quoted string"` (can contain spaces or other special characters) or a `unquoted.string` (no spaces or special characters)
**Note:** The values in the output file will either be a string or a number (whole or float, if it can be turned into a number it will be unless it has quotes)
**Note:** There is no type-checking, Mads will happily let both a number and a string be in the same key, this is a feature to allow more complex properties

Fields have 3 different types.
 - Value
 - List
 - Conditional List

The type will be auto determined per block unless declared in the [[Header]], anything that does not follow the type will raise an error.
The placement of the `key value` pair is dependent on what block it is in. For example:

```javascript
[foo.bar]
  * cow: "moo"
  * pig: "oink"
  * pig: "snort"

  [start]
    * dog: "bark" { true }
    * dog: "grrr" { mad == true }
```

Will compile to:
``` json
{
  "foo" : {
    "bar" : {
	  // if put in scene block
      "cow": "moo", // value
      "pig": [ "oink", "snort" ], // list
      "interactions" : {
        "start" : {
	      // if put in interaction block
          "dog": [ // conditional list
            ["true", "bark"],
            ["mad == true", "grrr"]
          ],
	    }
      }
    }
  }
}
```

#### Value
Values are the default type for fields. These are values that appear only once per block and have no conditional.
The syntax for these is `* <key>: <value>`

#### List
Lists are when a field appears more than once inside of a block and have no conditional.
The syntax for these is `* <key>: <value>`

#### Conditional List
Conditional Lists are when a field appears any number of times *with* a conditional.
The syntax for these is `* <key>: <value> { <conditional> }`

### Naming Conventions
The key should *not* contain spaces and instead should use dashes when separating words.
Periods can be used to separate out categories and subcategories.

## Dialogue Lines

Dialogue lines are the meat of the Mads file, as they contain the content of the dialogues.
[[Core#Content Strings|Content string rules]] apply to all parts of the line.
When compiled, they will appear in the same order as they were written in.

### Syntax
Dialogue lines can appear only inside of [[#Interaction Definitions|interaction block]].
Their syntax is `? "<string1>", "<string2>", "<string3>" "etc."`

There can be infinite number of strings that appear in each line, as well as a infinite number of lines.

For example:
```javascript
[foo.bar]
  [start]
    ? "Bob", "Hello World"
    ? "Steve", "World", "Hello"
```

Will compile to:
``` json
{
  "foo" : {
    "bar" : {
      "interactions" : {
        "start" : {
          "dialogue" : [
            ["Bob", "Hello World"], // this is the first dialogue line
            ["Steve", "World", "Hello"] // this is the second dialogue line
          ]
        }
      }
    }
  }
}
```
### Naming Conventions
No naming conventions here.

## Standard Option

If Dialogue lines are the meat of Mads, then Standard options are the potatoes. These contain the options that be navigated to.
[[Core#Content Strings|Content string rules]] should apply to the line, but are not required.

### Syntax
Standard option lines can appear only inside of [[#Interaction Definitions|interaction blocks]].
Their syntax is `> "<display-text>" <reference-id> { <optional-conditional> }`

**Note:** If the conditional is omitted, `true` will be filled in for the conditional.
**Note:** There can be an infinite number of standard options per block.

The scene id is a [[Core#Reference Ids|reference id]] and is used to tell the game where to go for that option.

For example:
```javascript
[foo.bar]
  [start]
    ? "Steve", "Hello world"
    
	> "Hello Back" $.end { true }
 ```

Will compile to something like:
```json
{
  "foo" : {
    "bar" : {
      "interactions" : {
        "start" : {
          "options": [
              ["true", { "goto": "end", "text": "Hello Back"}
            ]
          ]
        }
      }
    }
  }
}
```

**Note:** The above code will not actually compile as the reference `$.end` does not exist yet
### Naming Conventions
No naming conventions here.

## Ad-Hoc Option

Ad-Hoc options are perhaps the most complex part of Mads, although they are among the most useful.
If following the theme of food, then these would be the elaborate garnish.
[[Core#Content Strings|Content string rules]] should apply to the line, but it is not required.

### Syntax
Ad-Hoc options can appear only inside of [[#Interaction Definitions|interaction blocks]].
Their syntax is `: "<display-text>" [ <optional-reference-id> ] { <optional-conditional> }`

**Note:** If the conditional is omitted, `true` will be filled in for the conditional.
**Note:** If the reference id is omitted, a random id will be filled in for the reference id.
**Note:** There can be an infinite number of standard options per block.

This syntax is a Interaction Definition and a Standard Options rolled into one.
It should be treated as a Standard Option, except that when reached it will also create a new [[#Interaction Definitions|interaction block]] (along with a new indent level) with the reference id that was supplied.
It should be noted that this is a just syntactic sugar for creating another interaction block and a standard option referencing it.

For example:
```javascript
[foo.bar]

  [start]
    ? "Bob", "Hello World"

    : "Hello Back" [start.hello] { true }
      ? "Bob", "Thanks!"
```

Is the same as:
```javascript
[foo.bar]

  [start]
    ? "Bob", "Hello World"

	> "Hello Back" $.start.hello { true }

  [start.hello]
    ? "Bob", "Thanks!"
```

Which will compile to:
```json
{
  "foo" : {
    "bar" : {
      "interactions" : {
        "start" : {
          "dialogue" : [
            ["Bob", "Hello World"],
          ],
          "options": [
              ["true", { "goto": "start.hello", "text": "Hello Back"}
            ]
          ]
        },
        "start.hello" : {
          "dialogue" : [
            ["Bob", "Thanks!"],
          ],
          "options": [] // this will always be here, even if no options are defined
        },
      }
    }
  }
}
```

### Naming Conventions
If the reference id is going to be user-defined, it should follow this format: `<parent-interaction-name>.<reference-id>`.
Periods are OK to use in certain places,  though they should still not be used in base [[#Interaction Definitions]].

For example:
```javascript
[foo.bar]
  [start]
    : "test" [start.test]
      : "foo" [start.test.foo] // when nested, the ids should be nested as well
        : "bar" [start.test.foo.bar] // same here
```

Despite the infinite nature of the nesting, they should **not nest more than 4 times**. Any more than that and the top level nests should be split up into explicit [[#Interaction Definitions]] to increase clarity.