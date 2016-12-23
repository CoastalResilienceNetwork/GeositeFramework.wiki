Google Analytics Event Tracking Guide:
https://developers.google.com/analytics/devguides/collection/analyticsjs/events#event_fields

Example code from Restoration Explorer app:
```js
ga('send',
'event',
{
  eventCategory: 'NJ Restoration Explorer', 
  eventAction: 'municipal click', 
  eventLabel: v + ' County -' + m
});
```

#### Explanation of code above:
* `eventCategory`: Should capture the region and app name. For regions that are states, use the state abbreviation. For other regions, work with other developers to come up with an agreed upon name.
* `eventAction`: What did the users do? Be more descriptive than just saying `click`.
* `eventLabel`: What do you want to capture. In the example above `v` is the county name and `m` is the municipality name.