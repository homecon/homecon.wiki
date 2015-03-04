# Documentation
## Item structure
Items are structured as either general or belonging to a specific room.
The general items are grouped in the file `knxcontrol.conf`. This contains general information, like mysql data, information about the building geometry, information about the systems present or around the building, and general measurement items required for the standard logics.

Each room item contains some information about the geometry of the room and the zone it belongs to and substructures `lights`, `windows`,`scenes` and `measurements`. Within these substructures items which communicate with KNX group addresses can be created.


## Logics