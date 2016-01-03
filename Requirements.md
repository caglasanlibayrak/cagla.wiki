**1. Introduction**

In this project, our purpose is to develop a mobile and WEB application in an object oriented programming language to make handicapped people’s life easier. At the end, this application will become a data center and people will be able to list and understand the violation types. This may increase the awareness for the difficulties of handicapped.

**Requirement 1.** The user shall enter his/her registration information and update his/her profile page.

**Requirement 1.1.** In sign up page, the user shall enter the following information.

* Last name
* First Name
* Email
* Password
* Username

**Requirement 1.2.** In login page, the user shall enter the following information.

* Username
* Password

**Requirement 1.3.** The system shall control validation and verification. If validation or verification is not supported, the system shall give the error messages as following:

In login page : "Check Username/Password!"

In sign up page: "Value required!"

**Requirement 1.4.** The user shall view and update his/her profile page.

**Requirement 1.5.** In profile page, the user shall add his/her photo and enter information about himself/herself.

**Requirement 2.** A citizen shall create and report any kind of violation against the handicapped people.  

**Requirement 2.1.** In the violation page, the user shall enter violation subject.

**Requirement 2.2.** The citizen shall choose the violation type from the dropdown box. 

* Pavement ramp
* Architectural obstacles
* Parking lot
* Bus stop
* Street furniture
* Access to buildings
* Indoor factors
* Other

**Requirement 2.2.** According to chosen violation type, the user shall select violation sub type.

Viloation sub types are listed below:

**Pavement ramp - sub types**
* Slope
* Ramp width
* Surface coating problem

**Architectural obstacles - sub types**
* Ground level difference
* Grid gap
* Grid gap - wrong orientation
* Surface coating problem
* Raise on the wall-size
* Raise on the wall-raise
* Unmounted free-standing object
* Unmounted free-standing object-Console
* Unmounted free-standing object-Height
* Obstacle on pavement

**Parking lot - sub types**
* Distance to entrance
* Distance between lots
* Security zone at the back
* Business center (existing)-For employees
* Business center (existing)-For customers
* Business center (new)-For employees
* Business center (new)-For customers
* Shopping, entertainment and sport center-For employees
* Shopping, entertainment and sport center-For employees
* Rail Station, Metro parking-For employees
* Rail Station, Metro parking-For customers
* Temples-For employees
* Temples-For customers

**Bus Stops - sub types**
* 1.Inner city, Building Wall on the back;
* Bus Stop-RoadToBackofBusStop
* Bus Stop-BackofBusStopToWall
* Bus Stop-Wrong sign placement
* Bus Stop-LeftpanelToSignDistance
* Bus Stop-NoHalfPanelOnTheRight

* 2.Inner city, Green field on the back;
* Bus Stop-RoadToFrontofBusStop
* Bus Stop-FrontofBusStopToGreenField
* Bus Stop-Wrong sign placement	
* Bus Stop-LeftpanelToSignDistance
* Bus Stop-NoHalfPanelOnTheRight	

* 3.Out of town;
* No indoor seat	
* No outdoor seat	
* No Ramp	
* No textured-surface on the ramp	
* Ramp width	
* Width of walk area in front of the bus stop	
* Distance from start of the bus stop to ramp	


**Requirement 2.3.** After the selection of violation type and violation sub type, the user shall enter numerical values (min , max, range ).

**Requirement 2.4.** In the application, there shall be description text areas. In these text areas, the user shall do followings;
* Describe the the violation and the problem specifically.
* Enter the address of the violation.

**Requirement 2.5.** The citizen shall upload a photo of the violation.

**Requirement 2.6.**The user shall detect the address of the violation by using geolocation.

**Requirement 2.7.**The citizen shall transfer the violation via entering submit button.

**Requirement 2.8.**In order to prevent the same violation entries in the application, violation type and geolocation values shall be controlled. In other words, one violation type and one geolocation value shall correspond to only one entry.

**Requirement 2.9.**Users shall list violations by filtering violation type or status.

**Requirement 2.10.**Users shall list violations that created by themselves.

**Requirement 2.11.**Users shall solve the problem and change the status of the violation as “closed”.

**Requirement 2.12.**Users shall update the violations.

**Requirement 3.** The user shall update his/her registration information.

The user  shall fill out a form containing the following information.
* Email
* Password

**Requirement 4.** After the users transfer the violation to the system, the system shall evaluate the violation.

**Requirement 4.1.** In order to decide whether it is a violation or not, the system shall know the violation standards.

**Requirement 4.1.1.** Standards for the people who can only walk with the help of the other people shall be set.

**Requirement 4.1.1.1.** Ramps and short steps shall be built instead of high steps.

**Requirement 4.1.1.2.** Quality of the floor is important for the people that can walk with crutches or a sticks. Thus, pedestrian lanes shall not be slippery and the holes shall not be so large in the roads.

**Requirement 4.1.1.3.** The duration of the traffic lamps in order to step across the road shall be long enough because these people walk slower than other people. 

**Requirement 4.1.2.**  Standards for the visually-impaired people shall be set.

**Requirement 4.1.2.1.** The height of the objects that protrude from the wall shall be between 685-2030 mm. 
 
**Requirement 4.1.2.2.** In sidewalks, passages, corridors and roadways, the height of the signs of  guidance from the floor shall be 2030 mm.

**Requirement 4.1.2.3.**In order to prevent crash, entrance to the places under the height of 2032 mm such as below stairs shall be inhibited via barriers.

**Requirement 4.1.2.4.** In sidewalks, passages, corridors and roadways, perceptible warnings and audio signals shall be placed.

**Requirement 4.1.3.** Standards for the ramps shall be set.

**Requirement 4.1.3.1.**  The slope of the ramp shall be at most 1/12.

**Requirement 4.1.3.2.**  The width of the ramp shall be 915 mm.

**Requirement 4.1.3.3.** The surface of the ramp shall be covered with non-slip material.

**Requirement 4.1.3.4.**  At the end of the ramp shall be plane.

**Requirement 4.1.3.5.**  Ramps shall be designed with perrons.

**Requirement 4.1.4.** Architectural obstacles shall be defined.

**Requirement 4.1.4.1.**  Broken floors shall be reported.

**Requirement 4.1.4.2.** Grills, pavements without ramps, holes and tree roots in the roads shall be reported.

**Requirement 4.1.4.3.**  The gaps in the grills shall not be greater than 13 mm.

**Requirement 4.1.4.4.**Banks, tables, grills, telephone cabins, rubbish bins and signs etc. shall not be placed in the center of the roads.

**Requirement 4.1.5.** Parking area standards shall be defined.

**Requirement 4.1.5.1.** Parking areas for the handicapped people shall be close to the entrance. 

**Requirement 4.1.5.2.** Parking areas shall be wide enough in order to maneuver comfortably.

**Requirement 4.1.6.** Public transportation standards area standards shall be defined.

**Requirement 4.1.6.1.** For the elderlies, pregnant and handicapped people, buses shall be designed with low platform.

**Requirement 4.1.6.2.** Measurements of the bus stations shall be standardized.

**Requirement 4.1.7.** City furniture on the outside shall be defined.

**Requirement 4.1.7.1.** Banks, barriers, plants, garbage boxes etc. shall be placed on the outside not to prevent the handicapped people’s walking way.

**Requirement 4.1.8.** For the handicapped people, accessing to the buildings shall be facilitated.

**Requirement 4.1.8.1.** Entrance of buildings shall be described easily and signs and colors shall conduct the people to the entrance.  

**Requirement 4.1.8.2.**For the ramps of the entrance, maximum slope shall be calculated.

**Requirement 4.1.8.3.**  Stairs shall be designed simple.

**Requirement 4.1.8.4.** Railings of the ramps and stairs shall be placed on both side of the ramps with the height between 900 mm and 1000 mm.

**Requirement 4.1.8.5.** At the beginnings and the ends of the ramps and stairs, railings shall continue 300 mm more.

**Requirement 4.1.8.6.**  On the first and last step, a textured surface shall be placed with a depth of 400 mm and a width of 800 mm.

**Requirement 4.1.8.7.** Height of  the steps shall be in between 250 mm and 300 mm.

**Requirement 4.1.9.** The elements of the buildings shall be standardized.

**Requirement 4.1.9.1.**  Door handles shall be designed simple and comfortably and shall be placed on 900-1200 mm high from the floor .

**Requirement 4.1.9.2.** If a revolving door exists in the building, a normal door shall also be exist .

**Requirement 4.1.9.3.** Corridors shall have 1800 mm width.

**Requirement 4.1.9.4.**  Elevators shall be designed for handicapped people and the cabin measurement shall  be  1100 mm x 1400 mm.

**Requirement 4.1.9.5.** In the elevators and the cabins, visual and audial announcement shall exist.

**Requirement 4.1.9.6.** Every building shall have a toilet for the handicapped people and the design shall be available for them.

**Requirement 4.1.10.** Lightening of the buildings shall be standardized.

**Requirement 4.1.10.1.**  Lightening shall be homogeneous .

**Requirement 4.1.11.**Colors of the buildings shall be standardized.

**Requirement 4.1.11.1.**The difference on the colors of walls, ceiling and the floors  shall be provided .

**Requirement 4.1.12.**Colors of the buildings shall be standardized.

**Requirement 4.1.12.1.**  The difference on the colors of walls, ceiling and the floors  shall be provided .

**Requirement 4.1.13.** Communication tools shall be specified in the places with evident signs.

**REFERENCES**

Mimari Erişilebilirlik Klavuzu, Özlem Belir

http://www.ozurlulervakfi.org.tr
