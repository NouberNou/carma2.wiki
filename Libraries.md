## Carma Libraries

### CUnit - Unit testing library

CUnit is a unit testing library for Carma.

You declare your test set of objects and run the test library against those objects. All of those objects will need to have tests defined. This is done by starting the test function name with `test`. These tests have to be member functions of each object. The library returns the name of each test ran, number of success, failure and inconclusive. Every test that fails, also returns an error message with an optional additional message.

#### Features
- Unit tests suite
- Assert functions

#### Available methods

- testAll - Test all objects in an array and returns test results
- test - Test object and return test results
- assertEquals ( EXPECTED, ACTUAL, MESSAGE (Optional) ) 
- assertNotEquals ( EXPECTED, ACTUAL, MESSAGE (Optional) ) 
- assertNotNull(VALUE, MESSAGE(Optional) )
- assertNull(VALUE, MESSAGE(Optional) )
- assertTrue(VALUE, MESSAGE(Optional) )
- assertFalse(VALUE, MESSAGE(Optional) )

#### Examples

##### Create a test method 
```javascript
private _testObject = new carma_object();
_testObject.testOne = function() {
    carma.CUnit.assertNull(objNull);
};
```

##### Run your tests
```javascript
var _tests = [_testObject];

var _testResults = carma.CUnit.testAll(_tests);
{
    diag_log(format(["_result of test: %1", _x]));
} forEach _testResults;
```

```javascript
var _testObject = new carma_object();
_testObject.testOne = function() {
    carma.CUnit.assertNull(objNull);
};
_testObject.test_playerNotIsNull = function() {
    carma.CUnit.assertNotNull(carma);
};
_testObject.test_myNumberIsTen = function() {
    carma.CUnit.assertEquals(10, 10, "Hey, our numbers don't match!");
};
_testObject.test_myNumberIsTen_failure = function() {
    carma.CUnit.assertEquals(10, 9 + 1, "Hey, our numbers don't match!");
};
_testObject.test_myNumberIsNotTen = function() {
    carma.CUnit.assertNotEquals(10, 11, "Hey, our numbers match! They shouldn't!");
};

_testObject.testTwo = function() {
    carma.CUnit.assertTrue(true);
};
_testObject.testThree = function() {
    carma.CUnit.assertFalse(false);
};

_testObject.testFour = function() {
    carma.CUnit.assertFalse(false, "Don't mess up!");
};

var _tests = [_testObject];

var _testResults = _cunit.testAll(_tests);
{
    diag_log(format(["_res: %1", _x]));
} forEach _testResults;

```

-------------
### JSON - JSON library

#### Features
- Convert Carma objects to JSON strings
- Convert JSON strings to Carma Objects
- Validate JSON strings

#### Methods

##### JSON.parse
Parse a JSON string to a Carma object.

**Parameters:**
- 0: _string_

**Returns:**
- _Carma object_

##### JSON.stringify
Convert a Carma object to a JSON string

**Parameters:**
- _0: Carma Object_

**Returns:**
- _string_

#### JSON parsing Examples

##### Carma objects to JSON string
Convert any Carma object to a [JSON](http://www.json.org/) string using `JSON.stringify`.
```javascript
myObject = new JSONObject();
myObject.name = "object";

myObject.data = [new JSONObject(), new JSONObject(), new JSONObject()];
{ 
    _x{"id"} = _forEachIndex; 
    _x{"value"} = (random 100); 
} forEach myObject.data;
var _jsonString = carma.JSON.stringify(myObject);
```
The above code outputs a string with the following contents:
```javascript 
{"name":"object","data":[{"id":0,"value":14.0339},{"id":1,"value":44.513},{"id":2,"value":78.4415}]}
```

##### Parse a JSON String to Carma object
JSON.parse returns a hashmap object with all keys set to the values from the JSON string.
All functionality normally available to a hashmap is also available to JSON objects obtained through `JSON.parse`.
```javascript
var _objRet = carma.JSON.parse('{"key": 1, "myArray": ["valueOne", "value2", 4], "testObj": {isValid: true, "date": "12/02/2015"}}');

// Check if variable exists
if (_objRet._hasKey("key")) then {
    // Do stuff
};

// Use variables from object
if (_objRet.testObj.isValid) then {
    // Do things
};
```