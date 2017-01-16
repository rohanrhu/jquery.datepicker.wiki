### Initializing Widget
You should initialize widget and get controller object.

```javascript
var $datepicker = $('.someDatepicker');
$datepicker.datepicker();

// Controller object
var datepicker = jQueryDatepicker.data($datepicker);
```

You can use methods like:
```javascript
console.log(datepicker.getDate())
```

### Methods

#### Method: setMode()
Switching mode such as selecting *date* or *start_date*.

```javascript
datepicker.setMode('date');
```

```javascript
datepicker.setMode('start_date');
```

#### Method: toggleMode()

```javascript
datepicker.toggleMode();
```

#### Method: getMode()

```javascript
console.log(datepicker.getMode());
```

#### Method: setDisabled()

```javascript
datepicker.setDisabled(true);
```

#### Method: setDate()

```javascript
datepicker.setDate({
    year: 2017,
    // jquery.datepicker accepts first month as 1
    // (built-in Date() class accepts first month as 0)
    month: date.getMonth()+1,
    day: 21
});
```

#### Method: setStartDate()
Same of *setDate()*.

#### Method: getDate()

```javascript
console.log(datepicker.getDate());
```

Output is like to:
```javascript
{
  "details": {
    "year": 2017,
    "month": 1,
    "day": 21,
    "dayofweek": 6
  },
  "date": "2017-01-20T21:00:00.000Z",
  "start_date": {
    "details": {
      "year": 2017,
      "month": 1,
      "day": 4
    },
    "date": "2017-01-03T21:00:00.000Z"
  }
}
```

If there is no **start_date** it comes as `start_date: false` or this method returns **false** if date is not selected.

#### Method: getStartDate()

```javascript
console.log(datepicker.getStartDate());
```

Output is like to:
```javascript
{
  "details": {
    "year": 2017,
    "month": 1,
    "day": 4
  },
  "date": "2017-01-03T21:00:00.000Z"
}
```

You can use this when *start_date* is selected but *date* is not selected.
It returns *false* if *start_date* is not selected.

#### Method: isDateSelected()

```javascript
console.log(datepicker.isDateSelected());
```

#### Method: isStartDateSelected()
Same of *isDateSelected()*.

#### Method: clearDate()

```javascript
datepicker.clearDate()
```

#### Method: clearStartDate()
Same of *clearDate()*

### Attributes

#### Attribute: is_disabled

```javascript
console.log(datepicker.is_disabled);
```