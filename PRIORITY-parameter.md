## Quick Info
Property | Description
--- | ---:
Optional | Yes
Key | `"priority"`
Values | A number indicating the priority
Default | Ignored

## Description
The PRIORITY parameter decides which cards to run and which cards to ignore.  
It's an optional parameter and cards without it won't be ignored.  
1. First PRIORITY looks at cards with the same FORS parameter (It only looks at cards with a PRIORITY value set)
2. It only runs the cards with the highest priority
> Please note, if multiple cards have the same priority values, and they're the highest priority, Black will run all of them.

## Values
The priority values should be a real number. For style, preferrably whole numbers. They can range far apart, or close together, it's really your choice.  
*The higher the number, the higher the priority!*
> Don't forget that the number should STILL be encased in quotes, even though it isn't text.

## Example
```javascript
{
  "actions": [
    {
      // Other Parameters
      "priority": "3" // Set a priority of 3
    }
  ]
}
```

> ### Learn more
> [[Next parameter: CONDITIONAL|CONDITIONAL parameter]]  
> [[All parameters|Card Parameters]]