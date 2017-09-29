## Quick Info
Property | Description
--- | ---:
Optional | Yes
Key | `"conditional"`
Value | A check for certain parameters
Default | Omitted

## Description
The CONDITIONAL parameter or conditional for short, check a certain if a certain condition is met.  
The condition may use the :force modifier to indicate that if it's not met. The card will not execute at all.  
> Please note that CONDITIONAL blocks the action from running, it *will* still show the card like normal.

If the :force modifier is not used the card will keep trying until the condition is met or until the UNTIL parameter is called.  
This parameter is optional and also doesn't interact with any other parameters.  
It's value should exist of at least two or three parts sperated by colons (:) and include:
* Either mood or sublevel
* A comparator (e.g. = or >, etc.) (Only when comparing sublevel)
* A value to compare to.

## Values
### Chastity
When comparing for chastity the value of CONDITIONAL is a combination of two parts:
* The declaration `chastity`
* Either `true` or `false` to check if the user is or is not in chastity.

For instance, when checking if the player is free of chastity, one would use: `"chastity:false"`.

### [[Mood|Mood]]
When comparing for mood the value of CONDITIONAL is a combination of two parts:
* The declaration `mood`
* The value `good`, `neutral`, or `bad`

For instance, when checking for a good mood, one would use:  
`"mood:good"`  
If the mood is neutral or bad, the CONDITIONAL is 'failed' and the action will not execute.

### Next or last instruction
When comparing for the next or last instruction the CONDITIONAL is a combination of two parts:
* The decleration `nextinstruction` or `lastinstruction`
* The type of instruction (or `mistress` for all masters and mistresses)

For instance, when checking if the next instruction will be a chance to cum, use: `"nextinstruction:chance to cum"`.

### Slidetime
When comparing for slidetime the value of CONDITIONAL is a combination of three parts:
* The decleration `slidetime`
* A comparator, namely: `==`, `>=`, `<=`, `>`, `<`, or `!=`
* The value to compare to in whole seconds, starting at 0

For instance, when checking for a slidetime that's not 10 use: `"slidetime:!=:10"`.

### Strokecount
When comparing for strokecount the value of CONDITIONAL is a combination of three parts:
* The decleration `strokecount`
* A comparator, namely: `==`, `>=`, `<=`, `>`, `<`, or `!=`
* The value to compare to at or above 0

For instance for, when checking for a strokecount above 10 use: `"strokecount:>:10"`.

### [[Sublevel|Sublevel]]
When comparing for sublevel the value of CONDITIONAL is a combination of three parts:
* The declaration `sublevel`
* A comparator, namely: `==`, `>=`, `<=`, `>`, `<`, or `!=`
* The value to compare to between 5 and -5

For instance for checking for a sublevel above 3 (which is about *submissive*):  
`"sublevel:>:3"`  
If the sublevel is 3 or lower, the CONDITIONAL is 'failed' and the action will not execute.

### The `:force` modifier
Add `:force` to the end of your CONDITIONAL value will change the way it behaves.  
Namely, when the CONDITIONAL is not met and normally 'failed', it will stop the card from running ever again.  
Therefor if you use the CONDITIONAL value `"sublevel:>:3:force"` and sublevel was at or below 3, the card would never run even if the sublevel would rise later.

### Example
An example for adding CONDITIONAL to your card
```javascript
{
  "actions": [
    {
      // START parameter
      "conditional": "sublevel:<:1" // Check if sublevel is less than one
      // Other parameters
    }
  ]
}
```

> ### Learn more
> [[Next parameter: TYPE|TYPE Parameter]]  
> [[Mood|Mood]] and [[sublevel|Sublevel]]  
> [[All parameters|Card Parameters]]