## Navigation

- [[#What is Mads]]
- [[#Standards]]
- [[#General Information]]

## Mads, a Dialogue Script

Mads is used to create complex dialogues using a simple, easy-to-read script.
Mads compiles `.mds` files to either `.xml` files or `.json` (preferred and default) files. Through the documentation each feature will show how it adds data to the output JSON file.

The unique nature of Mads (where the game is the dialogue engine, not Mads) allows many more platforms to use Mads versus other dialogue programs written in a specific language.
This approach does have some pitfalls:
1. It requires potentially more effort to implement Mads into a game as the game itself has to implement the dialogue engine (however this also allows for more freedom)
2. Some features are harder to implement than others (see [[#Cross Scene Jumping]])

To address the second pitfall above, a system has been created detailing what are required features and what are not.

### Required Feature
These are core to the operation of Mads, and it will not work without them.
Assume everything is a required feature unless told otherwise.

### Non-required Feature
These features are nice-to-have but are not required and Mads will work without them.

## Standards
### Content Strings
[[#Non-required Feature]]
These are recommended ways of doing colors or text replacement.
Mads treats them as regular strings as it is up to the reader of the output file (the game) to parse them.
- For content strings with replaceable content in them, `{<replacement-identifier>}` is usually the preferred way to do text replacement
- The player name replacement string however can be (but is not required to) truncated to just `[@]`
- Text colors (again, this is not required, just an alternate syntax) can be represented as `<color-letter>{<colored-text>}`
	- This way of doing colors allow very easy replacement with `}` being replaced with the `reset` color and `B{` (or something else) being replaced with the `blue` color

Mads also has in-text replacement capabilities using the syntax `<replacement-text>()` as if a function is being called to insert text. These are replaced by the Mads compiler itself, and require no action on the part of the actual game engine.
- These are defined when the Mads compiler is called using the syntax `<key>:<value>`
- Any of the preprocessor flags can be accessed by placing `mads.` in front of it
	- For example `mads.cos()` will be replaced (inside of a content string) with the contents of the preprocessor flag `COS`
	- If the key of the replaced values does exist a *warning* will be raised and it will not get replaced

### Indentation & Whitespace

Indentation is used to separate out blocks from other blocks. Spaces are preferred in either 2 or 4 spaces for each block.

Whitespace should be used when most helpful, however the only time whitespace should be used in a line is between the `display text` and the `reference id` parts of the [[#Standard Option]] to align all reference ids on the same column.
Whitespace should also be used between the starting token (`>, :, *, ?`) and the first value or key.
No whitespace should exist inside of any `[reference-id]`.

### Conditional Formatting

Conditionals `{ ...something }` should always have whitespace before and after the actual conditional part.
```
Correct: { true }
Wrong: {true}
```

### Scene Layout

Scenes should be laid out with fields first, then dialogue definitions.
### Interaction Layout

Interactions should be laid out with dialogue lines first, then standard options, then ad-hoc options, then fields.

## General Information
### Reference Ids
Reference Ids are how scenes and interactions can be referenced. A complete (or 'full') reference id will consist of `<primary-scene>.<secondary-scene>.<interaction>`.

#### Full Reference Ids vs. Local Reference Ids
Full reference ids is the usual full syntax of the reference id, while a local reference id only refers to another interaction inside of a scene.
The syntax for a local reference id is `$.<interaction>` as the dollar sign means 'my scene'.
Full reference ids can be used anywhere, however, if [[#Cross Scene Jumping|cross scene jumping]] is not supported, the full reference id can only refer to another interaction inside of the scene.

#### Cross Scene Jumping
[[#Non-required Feature]]
Cross Scene Jumping is a feature that allows a Standard Option to start a interaction from another scene, or even another NPC entirely.

Cross scene jumping allow the reference ids to reference something **outside** of the current scene.