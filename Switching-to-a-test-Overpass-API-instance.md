1. In Chrome, download Extension **Switcheroo Redirector 1.33**

2. Add a new URL replacement rule in this extension to redirect traffic to the test instance.
* From: `http://overpass-api.de/api/`
* To:   `http://dev.overpass-api.de/api_mmd/`

https is also supported:
* From: `https://overpass-api.de/api/`
* To:   `https://dev.overpass-api.de/api_mmd/`

Make sure to enable each redirect rule by clicking on the respective checkbox. Redirects can be disabled at any time by unchecking a rule.

3. Done. 

Sites like http://www.openstreetmap.org/query?lat=43.5444&lon=-6.4341 now send their Overpass request to the dev instance.








