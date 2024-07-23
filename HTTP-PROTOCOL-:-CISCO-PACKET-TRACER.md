# DAY 06

## CISCO PACKET TRACER 

Packet Tracer is a cross-platform visual simulation tool designed by Cisco Systems that allows users to create network topologies and imitate modern computer networks. The software allows users to simulate the configuration of Cisco routers and switches using a simulated command line interface.


# SIMULATING A HTTP PROTOCOL USING CISCO PACKET TRACER

## STEPS 

1.  Install and setup cicso packet tracer, sign-up with any account.

![image](https://github.com/user-attachments/assets/11663e48-5100-4650-8a93-74ecb45dbb15)


2.  You can see the list of icons at the bottom left corner, drag and setup three PCs, a switch, and a server. Also give wire connection from server to switch, and connect those PCs to switch.

![image](https://github.com/user-attachments/assets/a36a0be5-1e56-4f23-ad3d-d7c115583530)


3.  Double click on the server icon, skip to Desktop tab --> select IP configuration --> set static --> IP address : 10.10.10.0 and subnet mask : 255.0.0.0

![image](https://github.com/user-attachments/assets/731228cb-69dd-4fdd-989b-0c78560d31a3)


4.  Same as server, double-click the PC1 setup the IP configuration : static IP address=10.10.10.1, for PC2 static IP address=10.10.10.2, for PC3=10.10.10.3

![image](https://github.com/user-attachments/assets/a9eb7a19-72ab-427b-b42f-74399a555760)


5.  After configuring the IP addresses for the three PC's, again double-click the server move to services tab and select HTTP.


![CPT 8](https://github.com/user-attachments/assets/007c8076-8db2-4926-8e87-087562b0426b)


Under HTTP select index.html --> edit --> build the html code and save the page.


![image](https://github.com/user-attachments/assets/38f3cfdd-896c-42aa-96f0-b70fee0b0d32)


Now select any PC --> double-click --> desktop --> web browser --> type the IP adress of server and click GO. You can view the webpage on the PC which is hosted by the server.

![Untitled-1](https://github.com/user-attachments/assets/9e2c5091-5572-4342-a724-49ec40a38345)
  