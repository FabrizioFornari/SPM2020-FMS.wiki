This application is suited for 3 kinds of users: municipalities, drivers and policemen.  
**Municipalities** use the app for adding into the system the various parking spaces that they want to manage “smart”, specifying, for each of them, address, coordinates, number of available spots (including covered and handicap reserved spots), fees, etc.  
**Drivers** use the app to search for a parking space.  
A driver can specify a location or a specific address and the app will show him a map centered in the aforementioned address with a radius of about 500 metres, along with all the available parking spaces in that area.  
Likewise, if the driver already knows the parking space where he wants to park his car, he can specify the name or the address of the parking space on the specific section containing the whole parking spaces list.  
In both cases, once the driver has selected a parking space, the app will show him the relevant parking data and he has two choices: he can reserve a spot for later specifying starting end ending date and time, otherwise, if he’s already in the proximity of the parking space, he can ask the system to assign him an immediately available spot.  
Once the app has assigned him a spot, he has got 5 minutes to park his car within the assigned spot, otherwise the system releases the assignment.  
**Policemen** use the app to search into the database for the relevant data about a specific parking spot or a specific car (license plate), with the aim of properly managing the various situations that can happen.  
The app is designed for sending to the policemen a notification when a spot is illegally occupied.  
The hardware component is abstracted but you can imagine that there are sensors whose aim is to let the system know whether a parking spot is occupied or not.  
If a spot is occupied, then an assignment must be registered into the database; if there is no current assignment for that spot, then the app sends a notification to the policeman, who can manage the violation in the proper way.  
The most common interactions between the application and the various users are shown in the BPMN diagrams section of this wiki.  
<br>
<img src="https://github.com/FabrizioFornari/SPM2020-FMS/blob/sprint_6/tests/src/main/webapp/images/photo_2021-03-02_10-42-09.jpg" width="900" heeight="600">
