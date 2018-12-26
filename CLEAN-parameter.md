## NOTICE
The current plan is to phase the CLEAN parameter out in favor of the `"no_clean"` [[FLAG parameter|FLAGS parameter]]

## Quick Info
Property | Description
--- | ---:
Optional | Yes
Key | `"clean"`
Values | `"true"` or `"false"`
Default | `"true"`

## Description
The CLEAN parameter allows blocking of a certain behaviour called clean-up. This happens when an action is being removed (when it's no longer active, when it's UNTIL parameter fires). This doesn't happen always and it's behaviour depends on the TYPE parameter the action has.  
The following table shows the behaviour of clean-up for each (affected) TYPE parameter, which can be blocked by using `"false"` for the CLEAN parameter:

Type | Behaviour
:--- | ---:
`"chastity"` | Removes/unlocks the chastity state (without using a key).
`"ctc"` | Resets ctc back at 'none' (`"false"`).
`"instruction"` | Removes the instruction.
`"item"` | Removes/unlocks the item (without using a key).
`"position"` | Resets the position back to 'Free'.
`"stop"` | Removes any blocking/allowing of quitting the tease.

The CLEAN parameter does nothing for all other TYPE parameters, or any actions with "instant" as their UNTIL parameter.

## Example
The following example doesn't reset the CTC to none after the UNTIL parameter has been met (which is on the next instruction card.)
```javascript
{
  "actions": [
    {
      "start": "draw",
      "type": "ctc",
      "fors": "instant",
      "action": "full",
      "until": "type:instruction:any",
      "clean": "false"
    }
  ]
}
```

> ### Learn More
> [[Next parameter: AFTER|AFTER parameter]]  
> [[FLAGS parameter (See "no_clean")|FLAGS parameter]]  
> [[All parameters|Card Parameters]]