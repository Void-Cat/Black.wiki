## Quick Info

Property | Description
--- | ---:
Optional | Yes
Key | `"delay"`
Values | `"#"`, where # is a number, at least 0
Default | `"1"`

## Description

The DELAY parameter includes information on the number of slides (pictures & cards) the card should wait until executing actions.  
It's an optional parameter and also doesn't interact with any other parameters.  
It's value should represent the flat number of slides to wait until executing the action.

## Value
The DELAY parameter should, if used be a String (surrounded by quotes) giving any number above -1.  
If not defined the default delay will be *"1"*.  
If the *"on"* TYPE is used however, the default delay is *"0"*.  
Example:
```javascript
{
  "actions": [
    {
      // START parameter
      "delay": "2", // A delay of two
      // Other parameters
    }
  ]
}
```

> ### Learn More
> [[Next parameter: CONDITIONAL|CONDITIONAL parameter]]  
> [[All parameters|Card Parameters]]