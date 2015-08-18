# Overpass API - mmd's test branch test754

Besides the main Overpass API instance on overpass-api.de, there's also a development server for testing various versions. From a hardware point of view, this system is almost identical to the production server, except for the physical storage: it uses slower hard disks instead of SSDs.

This wiki page provides an overview of all available fixes/enhancements available on mmd's test branch `test754`. It is currently deployed under the URL `http://dev.overpass-api.de/api_mmd/`

## List of currently deployed fixes / enhancements

### [Mixed regular expressions](https://github.com/drolbr/Overpass-API/issues/192)

The following query returned way(271221475) despite not all conditions being fulfilled.

```C
way(271221475) ["addr:city"] ["addr:hamlet"!~"."] [~"^addr:hamlet:.*$"~"."];
```

### [Multiple user support for (user:..) and (uid:..)](https://github.com/drolbr/Overpass-API/pull/225)

The user filter now supports multiple users:

```C
node.newnodes(user:Nakaner, "Nakaner-repair", bigbug21, mapper999);
```
### [Validation checks for poly statement](https://github.com/drolbr/Overpass-API/issues/158)

The poly filter didn't reject invalid lat/lon values, leading to excessive memory usage.

```C
area(poly:"-8.942558144440264 6.700476065356927 -16.994925894319273 2.459750793837504 318.5790026149714 -118.29062980910945");
```
### [Reduced small object creation](https://github.com/drolbr/Overpass-API/issues/196)

Backend optimization to avoid small object creation. Improves query performance by 17-45%

### [BBox ignores ways with just one node](https://github.com/drolbr/Overpass-API/issues/193)

Technically possible, although semantically questionable, OSM ways can only have a single node. Previously, Overpass API didn't return those ways when used along with a bbox filter.


## How to test this version

In overpass turbo, either add the following line to your Overpass QL

`{{data:overpass,server=http://dev.overpass-api.de/api_mmd/}}`

  -- or --

switch to the dev instance by setting the server URL to: 
 `http://dev.overpass-api.de/api_mmd/`
