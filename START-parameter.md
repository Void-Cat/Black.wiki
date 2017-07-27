## Quick Info

Property | Description
--- | ---:
Optional | No
Key | *"start"*
Values | *"start"*, *"draw"*

## Description
The START parameter includes information on when the card should start.  
It's not optional and doesn't interact with any other parameter.  
It can be either set to start a card at the start of a Tease or when the card is first drawn (displayed).

## Values
### *"start"*
Starts checking DELAY, CONDITIONAL, FORS, and UNTIL as soon as the tease starts.
Example:
```javascript
{
  "actions": [
    {
      "start": "start",
      // Other parameters
    }
  ]
}
```

### *"draw"*
Starts checking DELAY, CONDITIONAL, FORS, and UNTIL when the card is drawn (displayed).
Example:
```javascript
{
  "actions": [
    {
       "start": "draw",
       // Other parameters
    }
  ]
}
```

> ### Learn More
> [[Next parameter: DELAY|Delay Parameter]]  
> [[All parameters|Card Parameters]]