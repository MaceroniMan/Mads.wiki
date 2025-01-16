## Navigation

- [[#Extended Commands]]
- [[#Recommended File Tree]]
## Extended Commands

Extended Commands in Mads are divided into two categories; runtime and pre-runtime.
There are also pre-runtime replacements that Mads does.

### Flags
First, a quick note about flags. Flags are what the preprocessor uses as variables.
Flags are either defined (with a value) or undefined, with flags by default undefined and only purposefully defining them.
Flags are case-insensitive.
The preprocessor starts out with some flags by default:
- `COS` : The current OS (or `--target-os`) name
- `CTIME` : The time the compile started

### Runtime Extended Commands
Runtime extended commands are actual worded commands that give outside functionality to Mads, namely the `#import` command.

#### `#status <opt. message>`
The status command prints out to the command line a status message in the following formats based on the `--level` argument passed to Mads:

| Code          | Format                                                                               |
| ------------- | ------------------------------------------------------------------------------------ |
| `0`           | `<timestamp>`                                                                        |
| `1 (default)` | `<timestamp>: status update (or opt. message)`                                       |
| `2`           | `<timestamp> (<line-number>:<file-name>): status update (or opt. message)`           |
| `3`           | `<timestamp> (<line-number>:<file-name>) [<scope>]: status update (or opt. message)` |

**Note:** The scope in level 3 looks like this: `<primary-scene> → <secondary-scene> → <dialogue>`
### Pre-runtime Extended Commands
Pre-runtime Extended Commands are commands that run before any parsing has taken place, these commands allow for Mads to have different results depending on the flags passed to it.

#### `#if {<flag> is <value>}`
The if conditional command checks if the flag is the value, if not it will ignore all lines until the next `#endif`.
#### `#ifnot {<flag> is <word>}`
The if conditional command checks if the flag is the value, if so it will ignore all lines until the next `#endif`.
#### `#if <flag>`
The if conditional command checks if the flag is defined, if not it will ignore all lines until the next `#endif`.
#### `#ifnot <flag>`
The if conditional command checks if the flag is not defined, if so it will ignore all lines until the next `#endif`.
#### `#endif`
Ends a `if` block.
#### `#def <flag>`
Defines a flag name.
#### `#undef <flag>`
Undefines a flag name (deletes the content as well).
#### `#set <flag> <content...>`
Defines a flag (if it already exists then it clears it), then adds the rest of the line (**not including comments**) to the flag.
#### `#import <file>`
The import command is used for getting another `.mds` file and parsing it along with the current file.
This command happens during the preprocessor stage.

## Recommended File Tree

The `#import` command gives Mads a lot of options for file organization.
Although there is no "right" way, there are 3 recommended ways to lay out the file tree based on size.
A big factor is that no file should go over ~20 scenes per file, however **never** split up a NPC into separate files. 

### Singleton
This type contains everything in one file, useful for smaller games that do not require large and complex dialogues.

- Despite the fact that there is only one file, there is still a correct way to lay the file out
- The file should start with the `[.info]` header, and each scene should go after, with [[Line Types#Scene References|Scene References]] going directly before the actual definition

For example:
```mathematica
Project Dir
├── ... other files & folders
└── dialogue.exd
```

### Flat
These are used for tad bigger games, where one file would exceed the ~20 scenes per file rule.
First of all, all of the dialogue files should be in a separate directory to keep them all in one location.

- There should be one central file, that starts with the `#import` statements and ends with the `[.info]` header
- Then, each file should not go over ~20 scenes per file, but make sure to keep an entire NPC in one file
- The sub files should be all lowercase with dashes to separate words

For example:
```mathematica
Project Dir
├── ... other files & folders
├── dialogues
│   ├── main.mds
│   ├── dark-forest.mds
│   └── cool-npcs.mds
└── ... other files & folders
```

### Separated
These are used for games that have many NPCs and need a way to organize them.
First of all, all of the dialogue files should be in a separate directory to keep them all in one location.

- There should be only two files in the main dialogue directory
	- One that contains the `#import` statements (should be named `main.mds`)
	- And one that contains the `[.info]` header (should be named `info.mds`)
- The first reference of `main.mds` should be the `info.mds` file
- Any `#set` or `#define` should also be in the `main.mds` file
- Separate the NPC files out with logical reason
	- Each NPC file should be capitalized for each word with a dash between words
	- While each folder should be all lowercase with a dash between words
- When Mads is run, compile the `imports.mds`

For example:
```mathematica
Project Dir
├── ... other files & folders
├── dialogues
│   ├── info.mds
│   ├── imports.mds
│   ├── dark-forest
│   │   ├── Wizard.mds
│   │   ├── Rooster.mds
│   │   └── Talking-Chicken.mds
│   └── bright-castle
│       ├── Queen.mds
│       ├── Squire.mds
│       ├── Court-Jester.mds
│       └── Castle-Knight.mds
└── ... other files & folders
```