# First Step
Build BloodhoudHelper project and add a reference to BloodhoundHelper.dll.

You can use the ExampleWebApp in the repository or the guide below to get started!

# Attributes
Decorate your classes with the data attributes for the data you would like to be returned using the [documentation here.](https://github.com/flower189/BloodhoundHelper/wiki/Attributes)

# Using the Bloodhound Helper.
1. Create an new instance of `Bloodhound`.  
`IBloodhound bloodhound = new Bloodhound();`
2. Get the objects you want to return to Bloodhound (or use the search method included).  
`IEnumerable<int> results = _bloodhound.Search(numbers, query);` (Searching a list of integers).
3. Format the search results to send back to Bloodhound.  
`IDictionary<string, object>[] bloodhoundResults = _bloodhound.BuildResults(results);`
4. Transform them to JSON return the results. The below example is for MVC.  
`return Json(bloodhoundResults);`