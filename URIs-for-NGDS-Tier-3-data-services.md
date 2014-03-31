URIs, or Uniform Resource Identifiers, should be provided for each individual record of a tier 3 data service, and may dereference to an online resource. These online resources are representations of the service data, like an online file or XML representation of the individual record of a data service.  An implemented rewrite rule enables the return of these resources by inputting the URI into a web browser. For NGDS data services, all URIs should follow a pattern:

http://resources.usgin.org/uri-gin/[name authority]/[token]/[unique identifier]/

Following this pattern ensures that each record in a dataset will be unique in the entire system. 

For data in the Borehole Temperature Observation content model, the ObservationURI for a single record might look like this:

http:/resources.usgin.org/uri-gin/azgs/bhtemp/0003/

where “azgs” is the name authority, “bhtemp” is the token and “0003” is the unique identifier.  For all records in the Borehole Temperature dataset, the unique identifier should be the only part of the ObservationURI that changes.  See https://github.com/ngds/system-design/wiki/NGDS-URI-name-authorities and https://github.com/ngds/system-design/wiki/NGDS-Tier-3-Service-Names,-Layer-Names,-and-URI-tokens for currently indicated name authorities and tokens. 
