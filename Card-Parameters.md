## Card parameters in regular order.
This is the order in which you'd normally build up a card. Although it doesn't matter if you want to shuffle them about.

### [[START parameter|START parameter]]
The START parameter includes information on when the card should start.  
It's **not optional** and doesn't interact with any other parameter.  
It can be either set to start a card at the start of a Tease or when the card is first drawn (displayed).

### [[DELAY parameter|DELAY parameter]]
The DELAY parameter includes information on the number of slides (pictures & cards) the card should wait until executing actions.  
It's an optional parameter and also doesn't interact with any other parameters.  
It's value should represent the flat number of slides to wait until executing the action.  

### [[CONDITIONAL parameter|CONDITIONAL parameter]]
The CONDITIONAL parameter or conditional for short, check a certain if a certain condition is met.  
The condition may use the `:force` modifier to indicate that if it's not met. The card will not execute at all.  
If the `:force` modifier is not used the card will keep trying until the condition is met or until the UNTIL parameter is called.  
This parameter is optional and also doesn't interact with any other parameters.  
It's value should exist of at least two or three parts sperated by colons (`:`) and include:
* Either [[mood|Mood]] or [[sublevel|Sublevel]]
* A comparator (e.g. `=` or `>`, etc.) (*Only when comparing sublevel*)
* A value to compare to.

### [[TYPE parameter|TYPE parameter]]
The TYPE parameter indicates how the ACTION parameter should be interpreted, and what variables to modify.  
TYPE is **not optional** and works in tandem with the ACTION parameter.  
It's value should be a single type a long list of possible types.

### [[FORS parameter|FORS parameter]]
The FORS parameter indicates for which type of [[event|Events]] the action should be called.  
It's **not optional** and doesn't interact with other parameters.  
It's value would be a `type:` modifier.

### [[ACTION parameter|ACTION parameter]]
The ACTION parameter indicates what action to take if START, CONDITIONAL, DELAY and FORS are all passed.  
Most of the time ACTION is **non optional**. It works in tandem with the TYPE parameter.  
It's value depends on whatever TYPE is chosen.

### [[UNTIL parameter|UNTIL parameter]]
The UNTIL parameter indicates when an the card should no longer check for it's START, CONDITIONAL, and FORS parameters and when to stop executing the ACTION parameter.  
The UNTIL parameter is optional but when excluded will cause the Card to last until the end of the Tease.

### [[CLEAN parameter|CLEAN parameter]]
The CLEAN parameter allows blocking of a certain clean-up behaviour after the card in question is removed (after its UNTIL parameter has been met.)  
The CLEAN parameter is optional, and only has an effect on certain TYPE parameters.

### [[AFTER parameter|AFTER parameter]]
The AFTER parameter defines an action to run if the UNTIL parameter is called. Note that this can be a completely new CTIS action and can be used for some crazy shizzle.  
It's optional and never executes before UNTIL is called. *The one exeption being when using the 'on' TYPE*

### [[PRIORITY parameter|PRIORITY parameter]]
The PRIORITY parameter decides which cards to run and which cards to ignore.  
It's an optional parameter and cards without it won't be ignored.  

### [[FLAGS parameter|FLAGS parameter]]
The FLAGS parameter allows for extra options with certain TYPE parameters.
This parameter currently limited, and will always be optional, and probably not needed very often.