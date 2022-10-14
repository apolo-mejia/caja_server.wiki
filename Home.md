Welcome to the caja_server wiki!

This project is a code to run as a part of a Syracuza project, in the collection boxes (HIPARCO, DEDALO, ARISTARCO AND FILON). That actually works as a gateway between sensor and Cloud Services of the project (IRIS, HERODOTO, ARQUIMIDES AND ESTRATON). See full map of the ecosystem in ["Proyecto Siracuza"](http://central1.myddns.me/proyecto/).

Here is an image of a part of the project that the GPOS-

The system consist in:
1. A service, running in systemd, in change of all hardware connected to the RBP, (such as OLED screen, button, esp32 and others). Also gives a flags service for others modules e.g. web_app when they can no interact directly whit the OS. 
2. A server (web_app) based in flask act as web interface between the final user and the system, as well as gateway for measures and sensors around. 
3. A file tree used by the above modules. (awaiting for allocation in a linux's file structure).

Next: web_app modules API