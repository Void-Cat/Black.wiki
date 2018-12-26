## Quick Info
Property | Description
--- | ---:
Optional | Yes
Key | `"until"`
Values | `"end"`, `"instant"` or `type:` modifier
Default | `"end"`

## Description
The UNTIL parameter indicates when an the card should no longer check for it's START, CONDITIONAL, and FORS parameters and when to stop executing the ACTION parameter.  
The UNTIL parameter is optional but when excluded will cause the Card to last until the end of the Tease.

## Values
### `"end"`
Using the `"end"` value for UNTIL causes the card to keep executing until the end of the Tease is reached.  
This is mostly for formality, because excluding the UNTIL parameter will also have the same effect.

### `"instant"`
Using the `"instant"` value for UNTIL causes the card only to execute once.  
It's used mostly in combination with `"instant"` FORS parameter, to execute an action once.  
Using the `"instant"` value is preferred for single actions, even though it can be done with any other until value, because after UNTIL is met, the CTIS Action is no longer checked on.

### `type:` modifier
The UNTIL parameter, like the FORS parameter uses a `type:` modifier as value.  
**Please note that a `type:` modifier has nothing to do with a TYPE parameter.**  
The type modifier is built up out of two or three parts:
* It's callsign, namely `type:`
* The event one is looking for
* Extra information about this event

This tends to look like this:

Event | Extra info | UNTIL value | Description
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

### The `*` modifier
Unlike the FORS parameter, the UNTIL parameter can make use of a special `*` modifier.  
This modifier when applied can be used to indicate the amount of times an UNTIL parameter has to be met before it's actually passed.  
For instance, when waiting for two 'Nice Mistress' cards you can use `"until": "type:instruction:mistress*2"` to make sure the UNTIL value is only met after a second 'Nice Mistress' card.

### The `+` modifier
*Added in version 1.2.1.*
Along with the `*` modifier, the UNTIL parameter can make use of the `+` modifier.
This modifier delays execution of the UNTIL parameter and the AFTER value after the until is initially met.
This means that if you have `"until": "type:instruction:mistress+1"` the ACTION will execute for one more slide (if CONDITIONAL, START and FORS are met).

### Example
The following example shows a card which runs for until a 'Chance to Cum' card appears:
```javascript
{
  "actions": [
    {
      // Other Parameters
      "until": "type:instruction:chance to cum"
    }
  ]
}
```
Also note that if the UNTIL parameter is used as the last parameter, no comma should follow it's value.

> ### Learn More
> [[Next parameter: CLEAN|CLEAN parameter]]  
> [[All parameters|Card Parameters]]