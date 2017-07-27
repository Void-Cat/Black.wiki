## `.ctis` card
A `.ctis` card is actually just a glorified JSON Object. Which will be parsed to a javascript object by Black. Please note that getting *everything* correct in a JSON file is crucial, or it will fail to parse.

## JSON basics
### Everything in quotes
Unlike javascript objects JSON objects require keys to be in quotes. Black only accepts strings as values, so those should be in quotes too. Example:
```javascript
{
  "foo": "bar"
}
```
Doesn't that look great?

### Brackets
A JSON (and a javascript) object uses two types of brackets. Curly brackets (`{}`) and square brackets (`[]`).
There's an important difference between the two! Curly brackets indicate an object, with keys and values as shown above.
Square brackets indicate an array, a simple list of values for instant:
```javascript
["cat", "fish", "duck", "fire"]
```

### Comma's
Comma's are pretty in code overall, and logical in arrays, as shown just above.
They're alsow very important in arrays. If another key/value pair follows the preceding one, you should always put a comma there!
```javascript
{
  "lorem": "ipsum", // Comma nessecary!
  "dolor": "sit" // No comma allowed!
}
```

## CTIS Card build up
First things first, for a JSON to be parsed as javascript object we need to start out by encapsulating everything in curly brackets. After that Black expects a variable 'actions'. Actions is an array of actual *CTIS Actions*. **This is always the same.** It looks likes this:
```javascript
{
  "actions": [
    {
      // A CTIS Action
    },
    {
      // Another CTIS Action
    }
  ]
}
```

A CTIS Action should consists of at least the following 'parameters':
* [[A START parameter|START parameter]]
* [[A TYPE parameter|TYPE parameter]]
* [[A FORS parameter|FORS parameter]]
* [[An ACTION parameter|ACTION parameter]] *Can be excluded if the TYPE parameter is `key`.*
* [[An UNTIL parameter|UNTIL parameter]] *Can be excluded if the effect should last the entire tease.*

Additional parameters which can be defined are:
* [[CONDITIONAL parameter|CONDITIONAL parameter]]
* [[DELAY paramater|DELAY parameter]]
* [[AFTER parameter|AFTER parameter]]

### Example
The following is an example `.ctis` file for a CTIS card which increases the strokecount by 1 each slide until the next instruction card:
```javascript
{
  "actions": [
    {
      "start": "draw", // The card starts checking it's parameters for each event, after it's drawn.
      "type": "strokecount", // The card will modify the strokecount.
      "fors": "type:picture", // The card will execute it's action whenever a picture is displayed.
      "action": "+1", // The strokecount (defined by TYPE) will add 1, whenever called (depending on FORS and START).
      "until": "type:instruction:any" // The card will stop executing whenever any instruction is displayed.
    }
  ]
}
```

> ### Learn more
> [[About CTIS Paramaters|Card parameters]]  
> [[About Black's Cardmaker|Black Cardmaker]]