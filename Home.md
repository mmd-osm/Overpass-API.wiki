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


## How to test this version

In overpass turbo, either add the following line to your Overpass QL

`{{data:overpass,server=http://dev.overpass-api.de/api_mmd/}}`

  -- or --

switch to the dev instance by setting the server URL to: 
 `http://dev.overpass-api.de/api_mmd/`
