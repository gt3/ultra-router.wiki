Here is a quick read to familiarize yourself with the core concepts and terminology of ultra router.

### path key
String representation of a route or part of it. For example: "/new-cars/:year/:make/:model"
- *identifier*: Part of the path key whose value is derived dynamically from the request. Useful in matching multiple routes or validating routes. For e.g. ":year"
- *literal*: Part of the path key that always produces the same match - everything but identifiers.

### spec
An object that identifies a route with one or more path keys, and an action to invoke on match. For example: `spec('/places','/places/chicago','/places/mumbai')(next, err, failure)`

Path keys in a spec will be evaluated from left to right. Path key at position 0 is known as *primary* path key. Primary path key must match succesfully for remaining path keys to be considered for matching.

A spec will either resolve or reject the request to match. No more than one spec can resolve during a match.

- *resolve*: `next` or `err` will be called to resolve an exact match or a partial match, respectively. `next` is required, and will be used if `err` is not provided.
- *reject*: `failure`, if provided, will be called if the spec did not resolve. Reject is issued after resolve.

With our places spec shown above:
1) Request for `/places/boston` will resolve with a partial match - `err` will be called. If err is not provided or null, `next` would've been invoked instead.
2) Request for `/local-places` or `/local-places/chicago` wil not resolve. `failure` will be invoked once all specs are checked.

### match
Route configuration object that provides entry point to (match, resolve, reject) one or more specs.

### prefixMatch
Type of match object that wraps given match object with a prefix. i.e. result of the prefix match determines invocation of containing match object.

### container
Represents runtime environment that dispatches routing requests to matchers.

### mismatch
Route configuration object to invoke an action when a set of path keys fail to match.

### settle
Phase after match/resolve to reject specs and run mismatchers.
