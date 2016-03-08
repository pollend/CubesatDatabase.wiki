#Database

* tld if it is in orbit. id for object in space 
* content - should describe the satellite with pictures and what not. i.e selling the sat
* name - name of the satellite
* wiki - a link that points to a wiki <-- might not be necessary and could be described in the content

### status
- planning
- design
- built
- manifest
- launched
- failed


### possible states
- active
- in-orbit
- in-development
- data-collection 
- data-analysis
- inactive
- de-orbited
- entry-closed

the state should be track from one state to the next with the current date, the state of the parts and any additional notes.

#Overview

- Track failure state and link the failure modes to the vendor 
- link failures back to part and vendor and successes
- probability of part failing for a time period
- list out failures for vendor and part
- determine failure mode of parts in detail and list them out on the component page with vendor comments
- title for the satellite
- a description of the satellite
- a list of all the states that the satellite went through
- current status of the satellite
- a list of the parts used by the satellite
- could potentially group parts by vendor

#Pages

##List Page

The list page is a large list of sats and their current status and state. successes will be marked as green while failures will be marked as red. 

##Single Page

This should be a single page that describes the satellite, and features associated with this satellite. A list of vendors and parts should be placed to the right of the main content area showing the parts that the satellite takes advantage of. Below the parts list will be a accordion like menu that shows the current state and future states of the project. The owners of the sat should be able to cut this list short if a failure end up killing the sat.