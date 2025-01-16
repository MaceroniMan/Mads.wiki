The header is a special tag that allows the user to set parameters for how Mads functions. This page will be almost entirely Mads with comments.

```javascript
// this special top level tag declares the info section
// only fields and dialogue definitions are allowed inside of the section
[.info] 
  * version: 1.0 // the minmum version of the Mads parser that the file will work with

  // by default everything is true, though it is good practice to add them in
  // these are used for defining what the end program will be able to support
  * support: full-ref { false } // any full references will raise an error
  * support: scene-ref { true } // scene references will *not* raise an error

  [declare.scene] // sublevel to declare the types for each scene
    * field.types.foo: value // make foo a value always
    * field.types.bar: list // make bar a list always
    * field.types.foobar: conditional // make foobar a conditional list always

  [declare.interaction] // sublevel to declare the proper options for each interaction

    * field.require: foo // raise an error if foo does not exist in every scene
    * field.require: bar // also make bar required

  [compiler] // defines some compiler options (mostly output options)

    // sets what the compiler uses for all the static names, below are default
    * output.interactions: "interactions"
    * output.dialogue: "dialogue"
    * output.options: "options"
    
    * output.options.ref: "ref"
    * output.options.text: "text"
```


#### Note on Default Values
Default values do not exist, however they can be accomplished by making the field required, then by setting (in all cases for the default value) with a replacement value.
Then set that value at the top using a `#set` command.
For example, the default value of the `foo` field should be `"bar"`, so every 'empty' case of `foo` should be `mads.d_foo()`.
	Then at the beginning of the file do a `#set d_foo <default-value>`