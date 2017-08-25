## Quick Info
Property | Description
--- | ---:
Optional | Yes
Key | `"after"`
Values | Array of CTIS Action objects
Default | Omitted

## Description
The AFTER parameter defines an action to run if the UNTIL parameter is called. Note that this can be a completely new CTIS action and can be used for some crazy shizzle.  
It's optional and never executes before UNTIL is called.  
*The one exeption being when using the `"on"` TYPE!*  
When using the `"on"` TYPE, it uses AFTER's systems to execute the action, so if an AFTER value is included it will run when the START, CONDITIONAL and FORS parameters are passed, instead for waiting until UNTIL.

## Value
The AFTER parameter expects an array of CTIS Actions, like if it were the ACTION parameter with the `"on"` TYPE.  
This is easiest explained with an example. Following is one where the AFTER parameter sets strokecount to 5:
```javascript
{
  "actions": [
    {
      // Other Parameters
      "after": [
        {
          "start": "instant", // Start as soon as AFTER is called (so when UNTIL is met)
          "type": "strokecount",
          "fors": "instant",
          "action": "=5",
          "until": "instant"
        }
      ]
    }
  ]
}
```
There're no limitations to the AFTER variable, so nesting AFTER variables is possible, but often not nessecary.

> ### Learn more
> [[Next parameter: PRIORITY|PRIORITY parameter]]  
> [[All parameters|Card Parameters]]