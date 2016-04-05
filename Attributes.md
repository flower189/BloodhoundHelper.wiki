Bloodhound Helper uses attributes applied to your model to determine which properties of an object to search and build appropriate results from.

The attributes available and their use is outlined below.

# BloodhoundData
The `BloodhoundData` attribute specifies properties which will provided to Bloodhound as additional data which can then by used by typeahead for displaying results to the user.

## Properties
* Name - The name of the data property on the Bloodhound result.
* Format - The format to be applied to the property before being returned (optional).
    [BloodhoundData(Name = "dateOfBirth", Format = "{0:D}")]
    public DateTime DateOfBirth { get; set; }

# BloodhoundToken
The `BloodhoundToken` attribute specifies properties which will be searched for a matching string when a search is executed on a collection of these objects.

## Properties
* Format - The format to be applied to the property before being returned (optional).
    [BloodhoundToken(Format = "{0:D}")]
    public DateTime DateOfBirth { get; set; }

# BloodhoundValue
The `BloodhoundValue` attribute specifies the property which will be returned to Bloodhound for pre-populating the search box when a user is using typeahead.

## Properties
* Format - The format to be applied to the property before being returned (optional).
    [BloodhoundValue(Format = "{0:D}")]
    public DateTime DateOfBirth { get; set; }