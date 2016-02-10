

Planet Stats

timestamp min: 2005-05-01T14:56:35Z
timestamp max: 2016-02-01T01:59:58Z
lon min: -180.0000000
lon max: 180.0000000
lat min: -90.0000000
lat max: 90.0000000
nodes: 3200981527
ways: 328627638
relations: 3981413
node id min: 1
node id max: 3981056411
way id min: 37
way id max: 395196498
relation id min: 11
relation id max: 5933210
keyval pairs max: 432
keyval pairs max object: relation 87565
noderefs max: 2000
noderefs max object: way 12469343
relrefs max: 12775
relrefs max object: relation 1205151

-------------------------------------------------------------------------------
0.7.52 + minor issues branch, 
HEAD: commit 291bf9599facb4b6567446b02b8a9c6c9a4787ba
-------------------------------------------------------------------------------

../tools/osmconvert ~/download/planet-latest.osm.pbf --out-osm | buffer -m 20000000 | /srv/overpass0752/bin/update_database --db-dir=/home/mmd/db0752/ --meta  2> proc0752.log

-rw-rw-r-- 1 mmd mmd      786432 Feb  6 09:01 node_keys.bin
-rw-rw-r-- 1 mmd mmd          40 Feb  6 09:01 node_keys.bin.idx
-rw-rw-r-- 1 mmd mmd  2003697664 Feb  6 13:04 node_tags_global.bin
-rw-rw-r-- 1 mmd mmd      415837 Feb  6 14:00 node_tags_global.bin.idx
-rw-rw-r-- 1 mmd mmd  1967521792 Feb  6 12:50 node_tags_local.bin
-rw-rw-r-- 1 mmd mmd      401360 Feb  6 14:00 node_tags_local.bin.idx
-rw-rw-r-- 1 mmd mmd 28262662144 Feb  6 12:36 nodes.bin
-rw-rw-r-- 1 mmd mmd     1220376 Feb  8 11:09 nodes.bin.idx
-rw-rw-r-- 1 mmd mmd 15924461568 Feb  6 09:01 nodes.map
-rw-rw-r-- 1 mmd mmd      242988 Feb  8 11:09 nodes.map.idx
-rw-rw-r-- 1 mmd mmd 21574320128 Feb  6 14:00 nodes_meta.bin
-rw-rw-r-- 1 mmd mmd     2544632 Feb  6 14:00 nodes_meta.bin.idx
-rw-rw-r-- 1 mmd mmd           1 Feb  5 19:15 osm_base_version
-rw-rw-r-- 1 mmd mmd      262144 Feb  8 11:07 relation_keys.bin
-rw-rw-r-- 1 mmd mmd          24 Feb  8 11:09 relation_keys.bin.idx
-rw-rw-r-- 1 mmd mmd      262144 Feb  8 11:09 relation_roles.bin
-rw-rw-r-- 1 mmd mmd          24 Feb  8 11:09 relation_roles.bin.idx
-rw-rw-r-- 1 mmd mmd   225968128 Feb  8 11:09 relation_tags_global.bin
-rw-rw-r-- 1 mmd mmd       26223 Feb  8 11:09 relation_tags_global.bin.idx
-rw-rw-r-- 1 mmd mmd   239075328 Feb  8 11:09 relation_tags_local.bin
-rw-rw-r-- 1 mmd mmd       33339 Feb  8 11:09 relation_tags_local.bin.idx
-rw-rw-r-- 1 mmd mmd   566493184 Feb  8 11:08 relations.bin
-rw-rw-r-- 1 mmd mmd       16312 Feb  8 11:09 relations.bin.idx
-rw-rw-r-- 1 mmd mmd    24117248 Feb  8 11:07 relations.map
-rw-rw-r-- 1 mmd mmd         364 Feb  8 11:09 relations.map.idx
-rw-rw-r-- 1 mmd mmd   104333312 Feb  8 11:08 relations_meta.bin
-rw-rw-r-- 1 mmd mmd        4248 Feb  8 11:09 relations_meta.bin.idx
-rw-rw-r-- 1 mmd mmd    11927552 Feb  8 11:09 user_data.bin
-rw-rw-r-- 1 mmd mmd         312 Feb  8 11:09 user_data.bin.idx
-rw-rw-r-- 1 mmd mmd    91226112 Feb  8 11:09 user_indices.bin
-rw-rw-r-- 1 mmd mmd        2664 Feb  8 11:09 user_indices.bin.idx
-rw-rw-r-- 1 mmd mmd     1310720 Feb  8 05:26 way_keys.bin
-rw-rw-r-- 1 mmd mmd          56 Feb  8 05:26 way_keys.bin.idx
-rw-rw-r-- 1 mmd mmd  4230610944 Feb  8 09:42 way_tags_global.bin
-rw-rw-r-- 1 mmd mmd      639989 Feb  8 09:50 way_tags_global.bin.idx
-rw-rw-r-- 1 mmd mmd  3432382464 Feb  8 09:08 way_tags_local.bin
-rw-rw-r-- 1 mmd mmd      557537 Feb  8 09:50 way_tags_local.bin.idx
-rw-rw-r-- 1 mmd mmd 20921188352 Feb  8 08:34 ways.bin
-rw-rw-r-- 1 mmd mmd     1251944 Feb  8 11:09 ways.bin.idx
-rw-rw-r-- 1 mmd mmd  1581252608 Feb  8 05:26 ways.map
-rw-rw-r-- 1 mmd mmd       24124 Feb  8 11:09 ways.map.idx
-rw-rw-r-- 1 mmd mmd  3080978432 Feb  8 09:50 ways_meta.bin
-rw-rw-r-- 1 mmd mmd      224584 Feb  8 09:50 ways_meta.bin.idx

Total size: 98 GB

Start:  Feb  5 19:15
End:    Feb  8 11:09
Runtime: 63.9 hours


-------------------------------------------------------------------------------
0.7.54mmd / test_way_diffs
HEAD: commit 43a2b6e404130f4384f232a78335e88bb679ebaf
-------------------------------------------------------------------------------

-rw-rw-r-- 1 mmd mmd     1376256 Feb  8 23:54 node_keys.bin
-rw-rw-r-- 1 mmd mmd          40 Feb  8 23:54 node_keys.bin.idx
-rw-rw-r-- 1 mmd mmd  2662727680 Feb  9 03:01 node_tags_global.bin
-rw-rw-r-- 1 mmd mmd      415837 Feb  9 03:44 node_tags_global.bin.idx
-rw-rw-r-- 1 mmd mmd  2279473152 Feb  9 02:48 node_tags_local.bin
-rw-rw-r-- 1 mmd mmd      401360 Feb  9 03:44 node_tags_local.bin.idx
-rw-rw-r-- 1 mmd mmd 30511136768 Feb  9 02:35 nodes.bin
-rw-rw-r-- 1 mmd mmd     1220376 Feb 10 12:39 nodes.bin.idx
-rw-rw-r-- 1 mmd mmd  7620689920 Feb  8 23:54 nodes.map
-rw-rw-r-- 1 mmd mmd     1943888 Feb 10 12:39 nodes.map.idx
-rw-rw-r-- 1 mmd mmd 26095386624 Feb  9 03:44 nodes_meta.bin
-rw-rw-r-- 1 mmd mmd     2544632 Feb  9 03:44 nodes_meta.bin.idx
-rw-rw-r-- 1 mmd mmd           1 Feb  8 11:11 osm_base_version
-rw-rw-r-- 1 mmd mmd      458752 Feb 10 12:37 relation_keys.bin
-rw-rw-r-- 1 mmd mmd          24 Feb 10 12:39 relation_keys.bin.idx
-rw-rw-r-- 1 mmd mmd      327680 Feb 10 12:39 relation_roles.bin
-rw-rw-r-- 1 mmd mmd          24 Feb 10 12:39 relation_roles.bin.idx
-rw-rw-r-- 1 mmd mmd   249102336 Feb 10 12:39 relation_tags_global.bin
-rw-rw-r-- 1 mmd mmd       26223 Feb 10 12:39 relation_tags_global.bin.idx
-rw-rw-r-- 1 mmd mmd   276365312 Feb 10 12:38 relation_tags_local.bin
-rw-rw-r-- 1 mmd mmd       33339 Feb 10 12:39 relation_tags_local.bin.idx
-rw-rw-r-- 1 mmd mmd   653524992 Feb 10 12:38 relations.bin
-rw-rw-r-- 1 mmd mmd       16312 Feb 10 12:39 relations.bin.idx
-rw-rw-r-- 1 mmd mmd    15204352 Feb 10 12:37 relations.map
-rw-rw-r-- 1 mmd mmd        2912 Feb 10 12:39 relations.map.idx
-rw-rw-r-- 1 mmd mmd   107216896 Feb 10 12:38 relations_meta.bin
-rw-rw-r-- 1 mmd mmd        4248 Feb 10 12:39 relations_meta.bin.idx
-rw-rw-r-- 1 mmd mmd    13762560 Feb 10 12:39 user_data.bin
-rw-rw-r-- 1 mmd mmd         312 Feb 10 12:39 user_data.bin.idx
-rw-rw-r-- 1 mmd mmd   120913920 Feb 10 12:39 user_indices.bin
-rw-rw-r-- 1 mmd mmd        2664 Feb 10 12:39 user_indices.bin.idx
-rw-rw-r-- 1 mmd mmd     1441792 Feb 10 08:42 way_keys.bin
-rw-rw-r-- 1 mmd mmd          56 Feb 10 08:43 way_keys.bin.idx
-rw-rw-r-- 1 mmd mmd  5469175808 Feb 10 11:41 way_tags_global.bin
-rw-rw-r-- 1 mmd mmd      639989 Feb 10 11:48 way_tags_global.bin.idx
-rw-rw-r-- 1 mmd mmd  4633133056 Feb 10 11:14 way_tags_local.bin
-rw-rw-r-- 1 mmd mmd      557537 Feb 10 11:48 way_tags_local.bin.idx
-rw-rw-r-- 1 mmd mmd 16066215936 Feb 10 10:44 ways.bin
-rw-rw-r-- 1 mmd mmd      542168 Feb 10 12:39 ways.bin.idx
-rw-rw-r-- 1 mmd mmd   983719936 Feb 10 08:42 ways.map
-rw-rw-r-- 1 mmd mmd      192976 Feb 10 12:39 ways.map.idx
-rw-rw-r-- 1 mmd mmd  3349151744 Feb 10 11:48 ways_meta.bin
-rw-rw-r-- 1 mmd mmd      224584 Feb 10 11:48 ways_meta.bin.idx

Total size: 95 GB

Start:  Feb  8 11:11
End:    Feb 10 12:39
Runtime: 49.5 hours

