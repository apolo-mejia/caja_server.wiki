The server has been developed using flask, to be deploy in Apache server.

The module consist in several APIS.

## req_sensor.py
This API manage the communication between RBP and a ESP32 that works together (this SET is the gateway)
> The ESP32 can response via Serial port to the following calls:
> * "meas1": shows the acceleration values in x axis
> * "meas2": shows the acceleration values in y axis
> * "meas3": shows the acceleration values in z axis
> * "meas4": orders to a specific sensor to take the acceleration values, also generates tsample (duration) and nsamples (#samples) taken.         (return one line with delivery status)
> * "meas5": serialize a JSON: tsample (duration) and nsamples (#samples) taken.
> * "meas6": serialize a JSON with the X, Y, Z axis with a delay of 100ms. 

by Now 