Please find an overview of the methods available on `Bloodhound` below.

# BuildJson(object obj)
Returns a string containing JSON results ready to be sent to Bloodhound.

## Parameters
* obj - The object to create results for.

## Returns
A `string` containing results with specified information according to the applied data attributes.

# BuildResults(object obj)
Returns a dictionary array containing results ready to be serialized into a JSON response.

## Parameters
* obj - The object to create results for.

## Returns
An `IDictionary<string, object>` containing results with specified information according to the applied data attributes.

# GetData(object obj)
Gets the data for a specified object stored in a Dictionary.

## Parameters
* obj - The object to get the data for.

## Returns
An `IDictionary<string, object>` containing the data for the specified object.

# GetValue(object obj)
Gets the value for an object.

## Parameters
* obj - The object to fetch the value for.

## Returns
A `string` representing the value for the object.

# GetTokens(object obj)
Gets a `string[]` representing the tokens of the object.

## Parameters
* obj - The object to fetch tokens for.

## Returns
An array of `string`'s representing the tokens of the object.

# Search<TSource>(IEnumerable<TSource> source, string query)
Searches the provided collection for objects with property values containing the query as indicated by the `BloodhoundToken` attributes.

## Parameters
* TSource - The type of the objects to search.
* source - The object collection to search.
* query - The string to be searched for.

## Returns
An `IEnumerable<TSource>` of objects which match the criteria.