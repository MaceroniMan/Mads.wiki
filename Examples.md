## Navigation

- [[#Introduction]]
- [[#Hello World]]
## Introduction

As with any new script, good examples are key to the documentation.
Mads is no different, below are a few examples and the JSON they output.

## Hello World

```javascript
[steve.bar]

  [start]
    ? "Steve", "Hello World"

	> "Hello Back" $.end

  [end]
    ? "Steve", "Yay"
 ```

Compiles to

```json
{
  "steve" : {
    "bar" : {
      "interactions" : {
        "start" : {
          "dialogue" : [
            ["Steve",  "Hello World"]
          ],
          "options" : {
            [
	            "true",
	            {
	                "ref": "end",
	                "text": "Hello Back"
		        }
            ]
          }
        },
        "end" : {
          "dialogue" : [
            ["Steve",  "Yay"]
          ],
          "options" : { }
        },
      }
    }
  }
}
```