If a user needs to find people, services or assets (eg. a bookable space). Support users with ways to find what they need easily and quickly. 

There are different types of ‘find something’ scenarios, and it depends on what the user needs are. Think about what a user is trying to find, is it just about what is closest to them or does it involve other criteria?


## Scenario: check what is nearest and relevant
When a user needs to find a service, people, or asset based on location and/or criteria and preferences.

Development status:<br/>
<img src="images/pattern_ratings/pattern_rating_1_red.png" width="45" alt="Red rating" />

Research & testing rating:<br/>
<img src="images/pattern_ratings/research_rating_0.png" height="45" alt="No research" />

### When to use it
If there are multiple locations and types of services, to help users find where they can access services and what services are available for them. 


### When not to use it
If there is a small amount of locations and services which can be listed simply on a webpage, and do not require additional filtering, details or browsing by the user.


### How to use it
You should help users find what they need depending on how they want to search.

**When using this pattern in this scenario you need to:**
* Determine if there is any information that can be used to refine the results list down, or if it is just for the user to browse. 
* Based on the type of results and ways to search and browse, consider one of the example flows below, ‘Check what is nearest by browsing’, ‘Check what is best based on information and location.’
* Provide a results page that is most relevant, for example, a pre-filtered map with multiple results or a single result page if there is only one result.
* If possible always provide an option for users to choose to view all possible results.

<br/>

**Flow: Check what is nearest by browsing**

This should be used when a user is expected to browse and find what is best for them. This will usually include some form of context, a list that is viewable on a map, possibly with single pages for each result in the list. 
An example of this in use can be seen in our find a recycling centre example (link to this).

<a href="images/find-nearest.png" title="View larger image" target="_blank"><img src="images/find-nearest.png" alt="Check what is nearest by browsing flow" /></a>

<br/>

**Flow: Check what is best based on information and location**

Used when some form of prefiltering or question is helpful to direct the user to the most relevant results. For example this could be as simple as a single input for their postcode. You should only use fields that are relevant and will be used for the filtering of the results.

<a href="images/check-best.png" title="View larger image" target="_blank"><img src="images/check-best.png" alt="Check what is best based on information and location flow" /></a>

<br/>

#### Showing results

Following the flows, the questions on the pre-filter page will show different result pages depending on the data. These are some of the types of pages:

**A single result page:**
If there is only one possible result for a user’s answers then the user should be taken directly to that page containing relevant information. This page may also be a detailed information page for a single result.
For example, find a councillor in my area will only need a postcode to locate the councillor information and provide you with one result. Another example is [find my local council](https://www.gov.uk/find-local-council).

**Non-location based results:**
When the search yields more than one option and the results have no relation to location then they should be provided in a list view, they should still have filters if possible.

**Location based results:**
When the location is a key aspect of the results list, the list should be provided on a map alongside the option to view it as a list.

Review design [guidance for using maps and lists.](https://github.com/wearefuturegov/essex-service-pattern-library/wiki/how-to-use-maps). 

<br/>

### Examples
**Map example sketch**

In this example, we have used the data from the current Essex [find a recycling centre service](http://www.loveessex.org/find-your-nearest-recycling-centre/ ).
Using the principles of the Check ‘to find something’ scenario and the Essex Design System this data has been redesigned into a new view which can be seen below. 

The data is shown contextually in the list view with some of the most important data surfaced in the list, such as the address and opening times (which have been specified based on the current time of year). There is the option to view this list on a map, and there are filters that are contextual to the data set in the list, such as the vehicle and site restrictions and what can be recycled at each location.

**Find recycling centre list view:**

<a href="images/recycling-list.png" title="View larger image" target="_blank"><img src="images/recycling-list.png" alt="Find recycling centre list view UI design" /></a>

**Find recycling centre map view:**

<a href="images/recycling-map.png" title="View larger image" target="_blank"><img src="images/recycling-map.png" alt="Find recycling centre map view UI design" /></a>

### Considerations

- Provide users with different ways to view results that support them to find something. For example, a map allows people to filter and browse by location, whereas a list allows them to skim results by other criteria of interest. 
- Determine if a service that has multiple locations also have location specific services. For example, some recycling centres offer DIY waste or have vehicle restrictions, and this might be what people are looking for rather then what is closest. 
- Support users to find things more easily by breaking up search into steps. Don’t always present users with an unfiltered map as the first step in their task. For example, GOV.UK’s [get information about schools](https://get-information-schools.service.gov.uk/) provides ways to search by a specific type of information or results in browsing if searching by location.

### Services where this applies:
* Find a youth group 
* Find a recycling centre
* Find the priority schools in my area (find a school)
* Check if my postcode is within a radius of a grammar school
* Find a councillor
* Find childcare
* Find a library event
* Find services for SEN
* Find a course
* Find an event

### Research and resources
Example of map interface from GOV.UK [Get information about schools](https://get-information-schools.service.gov.uk/)

