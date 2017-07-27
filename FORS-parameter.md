## Quick info
Property | Description
--- | ---:
Optional | No
Key | `"fors"`
Values | `"instant"`, `type:` modifier

## Description
The FORS parameter indicates for which type of event the action should be called.  
It's not optional and doesn't interact with other parameters.  
It's value would be a `type:` modifier.

## Value
### `"instant"`
Using the instant value for the FORS parameter runs the ACTION immediatly as soon as the START, DELAY and CONDITIONAL parameters are met.  
If instant is used the ACTION will only be run the first time START, DELAY and CONDITIONAL are met. If it should run everytime use `"type:any"` or `"type:picture"` instead.

### `type:` modifier
The FORS parameter, like the UNTIL parameter uses a `type:` modifier as value.  
**Please note that a `type:` modifier has nothing to do with a TYPE parameter.**  
The type modifier is built up out of two or three parts:
* It's callsign, namely `type:`
* The event one is looking for
* Extra information about this event

This tends to look like this:

Event | Extra info | FORS value | Description
--- | --- | --- | ---
`any` | none | `"type:any"` | Triggers on any event.
`cum` | `any` | `"type:cum:any"` | Triggers when the user cums or ruins an orgasm.
`cum` | `full` | `"type:cum:full"` | Triggers when the user has a full orgasm.
`cum` | `ruin` | `"type:cum:ruin"` | Triggers when the user has a ruined orgasm.
`cum` | `edge` | `"type:cum:edge"` | Triggers when the user edges.
`instruction` | `any` | `"type:instruction:any"` | Triggers when an instruction card of any kind is shown.
`instruction` | Instruction type | `"type:instruction:bondage"` | Triggers when an instruction card of a certain type is show ('Bondage' in example)
`instruction` | `mistress` | `"type:instruction:mistress"` | Triggers when a 'Nice Mistress' or 'Rough Mistress' card is shown.
`key` | none | `"type:key"` | Triggers when the user uses a key.
`picture` | none | `"type:picture"` | Triggers when the slide changes to the next picture.

### Example
The following example shows a card that executes whenever the player has a full orgasm.
```javascript
{
  "actions": [
    {
      // START and TYPE parameters
      "fors": "type:cum:full",
      // Other parameters
    }
  ]
}
```

> ### Learn more  
> [[Next parameter: ACTION|ACTION parameter]]  
> [[All parameters|Card Parameters]]