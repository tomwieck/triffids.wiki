# Triffids Server API

Add and modify this document as we add and change endpoints.

See [Data Spec](https://github.com/tomwieck/triffid/wiki/Data-Spec) for the data returned.

## Endpoints

* `GET /api/v1/parks` 
    -- return a list of all parks
* `GET /api/v1/parks/{pcode}` 
    -- find details of the park identified by pcode
* `GET /api/v1/parks?lat=0.000&lng=0.000` 
    -- return the nearest park to this point

    * To achieve this: we can use the Parks and Green Spaces API with a lat, long and distance in meters passed in: https://opendata.bristol.gov.uk/explore/dataset/parks-and-greens-spaces/api/?geofilter.distance=51.439413,+-2.589423,+100

    * Details on the geofiltering here - https://help.opendatasoft.com/apis/ods-search-v1/#geo-filtering

* `GET /api/v1/trees/{pcode}` 
    -- show trees in this park
* `GET /api/v1/trees/{pcode}?latincode={latin_code}` 
    -- show trees in this park of this species
* `GET /api/v1/trees?lat=0.000&lng=0.000` 
    -- show trees at this location (within ? meters)

## HTTP Response codes

* 200 -- All ok
* 400 -- Bad syntax in Request
* 404 -- Not found, invalid route
* 500 -- Server fell over


## Notes

* `pcode` refers to the park code, or `site_code`, normally 6 characters, sometimes digits.
* We could also represent the location as `lat,lng` to give an endpoint like:
    `/api/v1/trees/51.2345,-2.123412` but I find that less clear

The normal way to describe an endpoint is:
`verb` `url` `noun` `modifiers`
and the noun is always the plural

So
GET https://api.triffids.org/api/v1/parks
`parks` is the noun. And
GET https://api.triffids.org/api/v1/trees?lat=0.000&lng=0.000
`lat` and `lng` are the modifiers.

With `/api/v1/parks/{pcode}` the pcode is the default modifier and becomes part of the URL, the singular version of the endpoint.
Similarly with `/api/v1/trees/{pcode}`

