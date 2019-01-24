> [[List of all ACTION values|ACTION parameter]]  
## Introduction
This is the page explaining how to create a proper ACTION value for the `"contact"` TYPE.  
The ACTION value is an object, similar to the complete action.  
Therefor, for the rest of this page (exept the example at the end) will be referring to the ACTION value:
```javascript
{
  "actions": [
    {
      // Other parameters
      "type": "contact",
      "action": // You are here
    }
  ]
}
```

## Settings
The contact value is built up out of a couple of settings. These settings are listed below:
### `"type"`
The contact type offers three different types of contact:

Type | Description
:---: | ---
`"message"` | The simpelest form, used to convey one-way text to the user.
`"prompt"` | A message with a textbox and a submit button, for getting textual/numerical answers
`"options"` | A message with multiple buttons for a choice-select approach


### `"text"`
The text you want to be in the message box. (This is not for the buttons when using `"options"`, that comes later)


### `"alert"` (previously `"color"`)
The type of the alert, changes the icon based on this value. Possible values are: `"info"`, `"success"`, `"warning"`, and `"error"`. The default value is `"info"`.

### `"time"`
The timelimit before the messagebox fades out. If omitted it will default to the one of the following values:  

Type | Default Time
:---: | :---:
`"message"` | 4.1 seconds
`"prompt"` | No limit
`"options"` | No limit


### `"pause"`
Provided with either `"true"` or `"false"` it can pause the Tease whilst the messagebox is displayed.  
If not provided, it will default to one of the following values:

Type | Default Pause
:---: | :---:
`"message"` | `"false"`
`"prompt"` | `"true"`
`"options"` | `"true"`


### `"timelimit"`
**Warning! Not the same as `"time"`!**  
This option should be provided with a complete action. This action will run if the set timelimit runs out before any other interactions are made with the box. (e.g. The submit button is pressed or an option is selected).  
For instance:
```javascript
"action": {
  "type": "options",
  "color": "blue",
  "text": "Some text",
  "time": "10000", // 10 seconds
  "options": {
    // Some options, not important right now
  },
  "timelimit": {
    "start": "draw",
    "type": "strokecount",
    "fors": "instant",
    "action": "/2", // Halves the strokerate when no option is selected.
    "until": "instant"
  }
}
```


### `"options"` (only for `"options"` type)
The options specify what buttons to spawn in the messagebox, and what should be done when they're pressed.  
This setting is another Object, and it's keys are the messagebox labels. The values should be complete actions to execute when the button is pressed.  
For instance:
```javascript
"action": {
  "type": "options",
  "color": "blue",
  "text": "Please select an option.",
  "options": {
    "Option A": {
      "start": "draw",
      "type": "strokecount",
      "fors": "instant",
      "action": "*2", // Doubles the strokerate when Option A is selected
      "until": "instant"
    },
    "Option B": {
      "start": "draw",
      "type": "slidetime",
      "fors": "instant",
      "action": "/2", // Halves the slidetime when Option B is selected
      "until": "instant"
    }
  }
}
```


### `"answer"` (only for `"prompt"` type)
The answer setting is used for processing answers given through the prompt. It's another object, of which the keys correspond to the value one expects to be entered. There's three sorts of keys you can provide.  

Key | Description
:---: | :---
`"prompt:x"` | The standard. If the entered prompt matches the x, this will fire.
`"else"` | If no other answer is found this will fire. Not required of course.
`"carry"` | This will carry the entered prompt to the ACTION of the action provided.

The following is an example of the `"carry"` key in action:
```javascript
"answer": {
  "carry": {
    "start": "draw",
    "type": "strokecount",
    "fors": "instant",
    "action": "//carry//", // Here: //carry// will be replaced with the entered prompt.
    "until": "instant"
  }
}
```
In theory the only TYPE values incompatible with `"carry"` are `"contact"` and `"on"`.


### Example
The following is a complete example of a contact card setting the strokecount.  
Here if the user decide to set the strokecount to 0, he/she will receive 2 keys.
```javascript
{
  "actions": [
    {
      "start": "draw",
      "type": "contact",
      "fors": "instant",
      "action": {
        "type": "prompt",
        "color": "yellow",
        "text": "Set a strokecount. Get 2 keys if you set it to zero.",
        "answer": {
          "carry": { // Carry will not prevent other answers from running
            "start": "draw",
            "type": "strokecount",
            "fors": "instant",
            "action": "=//carry//",
            "until": "instant"
          },
          "prompt:0": { // Watch the colons (:) here!
            "start": "draw",
            "type": "key",
            "fors": "instant",
            "action": "2",
            "until": "instant"
          }
        }
      },
      "until": "instant"
    }
  ]
}
```