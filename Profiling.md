# Download and Install RADICAL Analytics (RA)
```
git clone https://github.com/radical-cybertools/radical.analytics.git
git checkout rc/v0.46.3
pip install . --upgrade
```
# Prepearing the data

The requirements for RA is that in the same folder it can find the client side profiles, the agent side in a folder called pilot.0000
and the session json file. For example, we profiled a session called Test the folder tree should look like:
```
Test --
       |
       -- *.prof
       |
       -- pilot.0000 --
       |              |
       |              -- *.prof
       |
       -- Test.json
```
If any of these does not exist they need to be downloaded:

 1. Download json file of the session: Make sure ```RADICAL_PILOT_DBURL``` points to the DB which wa used to run the session
```          
radicalpilot-close-session -m export -s Test
```
 2. If the profiles are missing: Make sure ```RADICAL_PILOT_DBURL```points to the DB which wa used to run the session
```   
radicalpilot-fetch-profiles Test -s
```

After downloading the profiles there might be a need to do a small cleanup for duplicate files. Please check before proceeding with the next step


# Getting Data:
Assume we have a session called ```Test``` inside a folder called ```Test```.
Open a python of ipython terminal and do the following:

```
import radical.pilot as rp
import radical.analytics as ra
import radical.utils as ru

sid = 'Test'
src = 'Test'

session = ra.Session(sid=sid, stype='radical.pilot', src=src)

# Get the duration of executing all the units.
units = session.filter(uid=uid,etype='unit',inplace=False)
total_duration = units.duration(state=[rp.AGENT_EXECUTING,rp.AGENT_STAGING_OUTPUT_PENDING])
print total_duration
```

