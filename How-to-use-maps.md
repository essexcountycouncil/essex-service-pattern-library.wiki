**Why maps are important:**

- Maps provide great contextual geolocation. They provide an easy and interactive platform for browsing locations in a familiar way for many users, they are more engaging than a list of information and can provide further context to the locations found in the list. However it is important that maps are not the only way users can access the information, which is why a list view should always be provided alongside for accessibility. Maps can be important as they can open up other options that users may not have seen otherwise: 
- For example in the find a recycling centre example, a user may live in between two/three of the locations, but have only considered looking for the option in the nearest large town.  
- Another reason that geographical context can be important, is that when filtering a list by distance with the closest options first, often there are more important factors to consider to a location than purely its distance - environmental factors such as traffic and parking can change a users preference to a location that is not strictly the closest. 

**When a map might be useful:**

- You should provide a map when location is an important factor in how a user may want to browse to find what they are looking for. There should also always be the option of viewing the results in a list. Maps are especially useful when a user is expected to browse and make a choice based on a range of factors.  
- As well as showing all the options on a list for a user to browse, when viewing a single result an individual map should also be displayed showing the single results location, alongside the address that is easy to copy and paste. 

**When a map should not be used:**

- Maps should only be used when geographical location is an important factor for the user to make a choice. They should only be used in combination to a list of results.

**[See an example of this in use here](https://github.com/wearefuturegov/essex-service-pattern-library/wiki/Check-to-find-something#examples)**

## Guidance for listing results

**List requirements:**

- The list should be easily sortable via a dropdown selection, the “sort by” options should be preset to be what is most contextually relevant to the list; in most cases this would be sorted by A-Z when the title of the elements is most important. However if it makes more sense to sort the list by a different context by default then this should be done. For example when someone has searched by location with a town or postcode, the list should be sorted by default by the distance to which is closest. 
- The list should have filters that are specifically contextual to the results held within it, these should be also be prefiltered where applicable. In our recycling centre example (link to this) the filters include the location with an input for town/postcode and a search radius, they also include the opening hours, the vehicle or site restrictions and an option for what you can bring, as there are sites that have restrictions on specific items that can be recycled there. 
- It is very common that a list of entities or results may include geographically located data. If this is the case we recommend that you provide the ability for the data to be viewed on a map. 
- Key details to help users scan results. For example, type of service, distance to your location, status, viewable in the list view or on the map.