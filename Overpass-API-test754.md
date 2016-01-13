# A brief intro

Besides the main Overpass API instance on overpass-api.de, there's also a development server for testing various Overpass API improvements - without the risk to impact the main instance. From a hardware point of view, this system is almost identical to the production server, except for the physical storage: it uses slower hard disks instead of faster SSDs.

On this wiki page we will briefly go through all available fixes/enhancements available on my test branch [`test754`](https://github.com/mmd-osm/Overpass-API/tree/test754). The name is a bit arbitrarily chosen and has no special meaning. It is currently deployed under the URL `http://dev.overpass-api.de/api_mmd/`

BTW: Big thanks to Roland for applying for a [FOSSGIS fund (Förderantrag)](https://www.fossgis.de/wiki/F%C3%B6rderantr%C3%A4ge/Overpass_API_2015) and of course to FOSSGIS for approving the additional server. This makes the life of a contributor so much easier!

# OK, so what's new?

We take a brief look at all the changes, bug fixes and enhancements. Usually the link in the headline takes you to the Github issue (which has lots of additional detail to read on) or in some cases only a development branch.


## Performance

Due to an ever growing OSM data volume and of course all the attic data ranging back to September 2012, Roland decided to implement a backend compression feature to overcome storage constraints. Along with those changes, I started some performance analysis earlier this year. The result of those activities are summarized in this section. In general performance was an important topic for me and here the new server made reasonable measurements on a planet-scale possible.

### [LZ4 backend compression](https://github.com/mmd-osm/Overpass-API/tree/compression_lz4)

This branch uses lz4 for significantly higher decompression performance, replacing zlib. lz4 was chosen after checking a number of available benchmarks. Also the [list of current LZ4 users looked impressive](https://code.google.com/p/lz4/#LZ4_is_used_by) to me.

lz4 is now used as a standard shared library available on Ubuntu 14.04.

### [`around` filter with additional bbox pre-step](https://github.com/drolbr/Overpass-API/pull/167)

The bounding box approach is a pre step for the great circle distance calculation (which tends to be a bit expensive). For each object - be it a node, a way or a relation - a bounding box is now computed first. If different bounding boxes don't intersect (which is very cheap to calculate), there's no chance that any node, segment or way will intersect. By discarding some bboxes in a pair wise check, we're able to get some nice speed up: 

Example: (211 minutes before, less than 2 minutes now -> factor 120)

```C
[timeout:3600];
rel[name="Ille-et-Vilaine"][boundary=administrative];
rel(around:10000)['admin_level'='8'];out geom meta;
```

### [Delta mode for area creation](https://github.com/drolbr/Overpass-API/issues/141)

Instead of recreating areas from scratch every few hours, this new script takes advantage of the attic feature and only updates areas, if there's a change in one of the underlying objects since the last area creation. This way, the area creation runtime can be reduced from 8-10 hours down to 1 hour.

### [Reduced small object creation](https://github.com/drolbr/Overpass-API/issues/196)

Backend optimization to avoid small object creation. Improves query performance by 17-45%

### [out meta in foreach loop](https://github.com/drolbr/Overpass-API/issues/165)

Avoid reading full user details from disk for each `foreach` iteration. Significant speedups.

### [Way_Skeleton: reduce size of nds](https://github.com/drolbr/Overpass-API/issues/248)

Encoding all ways' nodes in varying integer encoding and delta diffs is already in use today for the widely adopted .osm.pbf (Protocol Buffer Format) file format. This patch provides a similar compression to Overpass API and reduces the respective information on a planet wide scale from 30 GB to about 7 GB (uncompressed figures). 

_Note: Due to the file format change, this patch is currently merged into a different branch for testing: https://github.com/mmd-osm/Overpass-API/tree/test_way_diffs_

## Bug fixes

Bug fixes are mostly very tiny patches.

### [Mixed regular expressions](https://github.com/drolbr/Overpass-API/issues/192)

The following query returned way(271221475) despite not all conditions being fulfilled.

```C
way(271221475) ["addr:city"] ["addr:hamlet"!~"."] [~"^addr:hamlet:.*$"~"."];
```

### [BBox ignores ways with just one node](https://github.com/drolbr/Overpass-API/issues/193)

Technically possible, although semantically questionable, OSM ways can only have a single node. Previously, Overpass API didn't return those ways when using a bbox filter.

### [Case (in)sensitivity on key regexes](https://github.com/drolbr/Overpass-API/issues/182)

Since about a year, regular expressions are also supported for keys. This patch enables the use of case-insensitive searches for that case.

### [Fix in QL conversion](https://github.com/drolbr/Overpass-API/issues/183)

This fix corrects an issue with inputset parameter being truncated when converting Overpass QL queries.


## Enhancements

Ideas for enhancements originated in Help OSM threads, Forum posts or by direct input from Users as Github ticket. There are for sure many more ideas out there on the Overpass API Github issue list, some of which seem be highly useful. 

### [Simplified query syntax for non-existent tags](https://github.com/drolbr/Overpass-API/issues/132)

Instead of `[key !~ ".*"]` you can now simply write `[!key]`.

Example: http://overpass-turbo.eu/s/c5I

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

### [Extended poly statement](https://github.com/drolbr/Overpass-API/issues/77)

Currently, area creation is mainly driven by certain hard-coded extraction rules, making it difficult to find an object inside an area, if that area hasn't been created in the first place. The extended poly statement tries to close this gap by re-using existing (closed) ways and converting them to a temporary area on the fly. 

Example: Benches in a name-less residential area.

![](https://cloud.githubusercontent.com/assets/5842757/5514424/a47afcfa-8834-11e4-97c4-fac74c212202.png)

*Note: there are still some issues with non-closed ways which need to be fixed.*

### [New statement `complete`](https://github.com/drolbr/Overpass-API/issues/95)

Originally requested by @jotpe to find streets with the same name, this statement can also be used to get river networks and many others.

Example: starting with a river, automatically retrieve all directly connected streams: http://overpass-turbo.eu/s/b14

![](https://cloud.githubusercontent.com/assets/5842757/5426940/e1adb27e-837b-11e4-9d28-96c953277814.png)

## Miscellaneous 

### [Limit available maximum query memory via .htaccess](https://github.com/drolbr/Overpass-API/issues/222#issuecomment-119260619)

Additional safeguard to prevent excessive memory usage for some queries.

### [Kill my queries now really killing my query](https://github.com/drolbr/Overpass-API/issues/214)

Previously, `kill_my_queries` did not have any effect anymore, the query just continued on the server. This patch now really kills the query via `kill -9`.

### [Attic: reduce memory consumption](https://github.com/drolbr/Overpass-API/pull/174)

Queries like the following example require a large amount of memory (>3GB). This fix reduces the memory consumption for those cases.

```C
[date:"2014-09-25T00:00:00Z"]
[timeout:600];
area["name:de"="Deutschland"]
    [boundary=administrative];
node(area)[railway=switch];
out count;
```

### [Support of Perl Regular expressions](https://github.com/drolbr/Overpass-API/issues/146)

**Experimental**

This patch switches regular expression handling to Perl regular expressions (PCRE), allowing negative look-ahead, instead of POSIX regular expressions.


# How to test this version

In overpass turbo, either add the following line to your Overpass QL

`{{data:overpass,server=http://dev.overpass-api.de/api_mmd/}}`

  -- or --

switch to the dev instance by setting the server URL to: 

 `http://dev.overpass-api.de/api_mmd/`

# Restrictions

* Database was built based on planet file `planet-150323.osm.pbf` and subsequent minutely updates. As a consequence `[date:...`] and similar attic function will probably not return meaningful data before March 23rd 2015 on this specific instance (by contrast the main Overpass API instance holds all object versions back to the license change in September 2012).