## Quick Info

Property | Description
--- | ---
Optional | No
Key | `"type"`
Values | `"chastity"`, `"contact"`, `"ctc"`, `"ignore"`, `"instruction"`, `"item"`, `"key"`, `"mood"`, `"on"`, `"position"`, `"setslide"`, `"skip"`, `"slidetime"`, `"stop"`, `"strokecount"`, `"sublevel"`

## Description
The TYPE parameter indicates how the ACTION parameter should be interpreted, and what variables to modify.  
TYPE is not optional and works in tandem with the ACTION parameter.  
It's value should be a single type a long list of possible types.

## Values
### `"chastity"`
The chastity value modifies wether or not the user is in chastity.
It's ACTION value should either be `"true"` or `"false"` depending on purpose.

### `"contact"`
The contact value allows a card to communicate with the user.  
It can show messages, prompt for a textual answer, and allow options.  
It's ACTION value is a complex object, denoting options, color, text, and more.

### `"ctc"` (Chance to Cum)
The chance to cum value modifies the chance to cum.  
This value can be provided as such or with the `:force` modifier.  
If the `:force` modifier is used (i.e. `"ctc:force"`), the player will be penalized if the chance to cum is not used before the UNTIL parameter is met.  
It's ACTION value should be:

Orgasm | ACTION value
--- | ---:
full | `"full"`
ruined | `"ruin"`
edging | `"edge"`
none | `"false"`

### `"ignore"`
The ignore value causes the next instruction card of a certain type to be ignored.  
The type of the next instruction card is provided in the ACTION parameter.

### `"instruction"`
The instruction value causes an instruction to appear on screen for the user to follow.  
Whatever the instruction reads is provided in the ACTION parameter.  
The instruction will only dissappear when the UNTIL variable is met.

### `"item"`
The item value causes an item to appear on screen in the item menu for the user to equip.  
Whatever the item's name is should be provided, and in which 'slot' it's placed, in the ACTION parameter.  
Slots aren't necessary or strict, but are recommended.  
The item will only disappear when a key is used on it or the UNTIL variable is met.

### `"key"`
The key value increases (or decreases) the amount of keys at the users disposal.  
Key's are used to unlock chastity belts or items.  
This is the only TYPE where an ACTION value is not neseccary.  
If no ACTION value is provided, Black will add 1 key to the user's pool.  
Otherwise, the ACTION value should define the amount of keys. (e.g. `"3"` will add 3 keys to the user's pool)

### `"mood"`
The mood value allows setting the mood to good, neutral or bad.  
The ACTION value provided should either be `"good"`, `"neutral"` or `"bad"` to do this.

### `"on"`
The on TYPE value causes nothing immediatly. It can be used to wait for a specific event to occur.  
The ACTION value for this should be an array of CTISActions to run when this events occurs.  
The event to wait on is specified as the `"FORS"` parameter.

### `"position"`
The position TYPE value sets the position displayed on screen for the user.  
This represents the position the user should be holding.  
The actual position text is provided by the ACTION value.

### `"setslide"`
Setslide sets advances to another slide.  
How it advances (or goes back) is defined by the ACTION value.

### `"skip"`
The skip value sets the slide to the specified instruction card, in the future or past.
How many instruction card it advances (or goes back) and to what instruction card it does, are defined by the ACTION value.

### `"slidetime"`
The slidetime value changes the time in seconds on each slide.  
The ACTION value for this TYPE value provides the adjustment for the slide time. 

### `"stop"`
The stop value modifies the users ability to quit the slide or it's penalisation.  
This TYPE value is also used for quitting the tease. It all depends on the corresponding ACTION value:

ACTION value | Description
--- | ---
`"block"` | Blocks the user from quitting the tease until the UNTIL parameter is met.
`"allow"` | Allows the user to quit the tease without being penalized for it until the UNTIL parameter is met.
`"quit"` | Quits the tease.

### `"strokecount"`
Used to adjust the strokecount for the user.  
Being very similar to slidetime, here also the ACTION value determines the adjustment by this card.

### `"sublevel"`
Used to set the sublevel (or submission level) to a value between 5 and -5.  
Here -5 is completely defiant and 5 is completely submissive.  
The ACTION value can be used to adjust the sublevel, by addition, subtraction or just plain setting.

### Example
The following is an example of a card which doubles the strokecount.
```javascript
{
  "actions": [
     {
       // START parameter
       "type": "strokecount", // Specify the strokecount TYPE
       // FORS parameter
       "action": "*2", // Double it
       // Other parameters
     }
  ]
}
```

> ### Learn more
> [[Next parameter: PRIORITY|PRIORITY parameter]]  
> [[ACTION parameter|ACTION parameter]]  
> [[All parameters|Card Parameters]]