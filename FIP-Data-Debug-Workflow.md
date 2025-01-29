1. Step 1 checkpoint:
a. C drive, "behavior data" folder. Specified in foragingSettings.json
b. Standard format:
   Behavior - raw.harp, json file (structure of each trial only related to this task), log file for the session
   Behavior-videos - if there's data
   Fib - if there's data
   Metadata-dir - rig.json (AIND rig definition), session.json (high-level info for the session, AIND format)
 
If everything goes well, shouldn't modify these files

2. Step 2 checkpoint:
a. How does the data get to the cloud?
   Aind_watchdog_service
b. When session runs there will be a manifest file created
   "Manifest"
   "Manifest_complete"
   Manifest is auto generated after the first trial finishes of the session.
   Manifests don't conflict each other - can run multiple sessions from the same mouse within a day.
c. Watchdog uploads the session data to VAST after it's done it'll move the manifest to manifest_complete
d. Does watchdog work?
   If it fails, bright red error message on the URL web. URL  http://aind-data-transfer-service/jobs
   If a manifest is "stalled", talk to Patrick@SIPE, "this manifest doesn't work, what should I do"
 
3. Step 3 checkpoint:
a. Watchdog transfers data from VAST to S3 buckets
b. If it shows "No data assets" 
   Two potential problems:
   Failed to upload to S3
   Or Failed to show up on CodeOcean
   If either happens, ask Jon Young@SciComp
 
4. Step 4 checkpoint:
a. "No processed data"
   "Processing errors"
   no nwb packaging.
b. If failed at this step, talk to Ahad Bawany@SciComp.