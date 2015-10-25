## Welcome to Operation Red Nose!

Operation Red Nose (ORN) is a volunteer-based service available during the holidays, which provides rides at the request of people who are not safe to drive their vehicles.  A team is dispatched to the client's location, to drive them and their vehicle home.  The rides are provided free of charge - but a donation is requested to support charities for local youth.

For more information see:
* [Wikipedia: Operation Red Nose](http://en.wikipedia.org/w/index.php?title=Operation_Red_Nose)
* [Official: Opération Nez rouge](https://operationnezrouge.com/en)

The Operation runs for a few weeks on-end during the holiday season, generally starting in November and ending early January.  On any particular day in the Vancouver region, there can be up to 400 calls for rides, and up to 50 driving teams servicing those rides.  Each driving team usually consists of 2 to 3 volunteers (designated driver, escort driver, navigator).  There are 3 to 4 call-takers, 3 to 4 team-dispatchers, and 1 to 2 dispatch coordinators.  All roles are staffed by volunteers.

ORN is a loose network of multiple Operations, each running mostly independently in separate jurisdictions that often span multiple suburbs or even cities.  When a ride request starts in one jurisdiction, but ends in another, it is usually transferred from one driving team to another at an agreed transfer point.

## The Challenge

It is not hard to imagine that coordinating all these moving parts is quite a challenging task.  Yet the excellent folks who volunteer their time, effort, vehicles, and yes patience, do so _manually_!  You read that right:  They coordinate everything using phones, slips of paper, a big table, a map, their memory of city locations, and their wits!

The challenge is to modernize this system with technology and applications to make the holiday season a little bit better for these volunteers, who are certainly deserving!

For a list of initial requests from the Vancouver-region dispatch coordinator, see:  [KidSport Operation Red Nose Requirements](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/KidSport-Operation-Red-Nose-Requirements.docx)

For more information about KidSport see: [Official: KidSport](http://www.kidsportcanada.ca)

## ORN Apps

The ORN Apps will be a suite of mobile apps for iPad and iPhone that interact to make the Operation run smoother, and to reduce a lot of the manual overhead and potential errors.

ORN Apps will include:
* Ops App - iPad app for Operations dispatchers to coordinate assigning driving teams to ride requests
* Intake App - iPhone app for call-takers to capture and submit ride requests from clients
* Navigator App - iPhone app for driving teams to receive assigned rides, get directions, and to report status and location
* Client App - iPhone app for people to request a ride easily, including location

A minimally viable ORN Ops App will be the initial app, followed by more features and apps in the future.

For a list of initial requirement stories see: [Trello: Operation Red Nose](https://trello.com/operationrednose)

## Technology

ORN Apps will leverage numerous iOS (Apple) mobile automated technology, but still operate in a manual-entry manner where possible.

Technologies include:
* Cell-phone calls
* Cloud-based infrastructure for storing and transferring ride requests and statistics
* Location determination via GPS, wifi, and/or cell
* Digital map display, including location pins for rides and driving teams
* Geocoding street addresses to and from location coordinates
* Tab-based GUI to change perspective from rides, to teams, to the map

## Screen Wireframe Sketches
[ORN Ops Rides Sketch](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/Images/ORN-Ops-Rides-Sketch.jpg)
![ORN Ops Rides Sketch](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/Images/ORN-Ops-Rides-Sketch.jpg)

[ORN Ops Teams Sketch](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/Images/ORN-Ops-Teams-Sketch.jpg)
![ORN Ops Teams Sketch](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/Images/ORN-Ops-Teams-Sketch.jpg)

[ORN Ops Map Sketch](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/Images/ORN-Ops-Map-Sketch.jpg)
![ORN Ops Map Sketch](https://github.com/4johnny/OperationRedNose/blob/master/Documentation/Images/ORN-Ops-Map-Sketch.jpg)