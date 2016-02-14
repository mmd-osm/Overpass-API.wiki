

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


Total size: 98 GB

Start:  Feb  5 19:15
End:    Feb  8 11:09
Runtime: 63.9 hours


-------------------------------------------------------------------------------
0.7.54mmd / test_way_diffs
HEAD: commit 43a2b6e404130f4384f232a78335e88bb679ebaf
-------------------------------------------------------------------------------



Total size: 95 GB

Start:  Feb  8 11:11
End:    Feb 10 12:39
Runtime: 49.5 hours



Area creation:

  28h 55min  - 0752
  10h 45min  - 0754
