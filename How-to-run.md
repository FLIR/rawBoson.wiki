rawBoson -p<serial port> -b<baudrate> c_command [x_data_0 x_data_1 .... x_data_n] [v][a]

- **serial_port** is the full path to the Serial Port device. Ex: **/dev/ttyUSB0**
- **baudrate** is the speed of the camera attached. Ex: **115200**
- **c_command** is the Boson command that we want to send. Ex: 50002 gives you the serial number
- **x00** are the parameters of the function in case they are needed.
- **v** : verbose mode.
- **a** : ascii mode for answers gotten from Boson


    **./rawBoson**
    rawBoson -p<serial port> -b<baudrate> c_command [x_data_0 x_data_1 .... x_data_n] [v][a]
    ( rawBoson -p/dev/ttyAMC0 -b921600 c50002 v  -> provides serial number )
      v -> verbose, print advanced output on screen
      a -> ascii: print answers in ASCII
      b -> ascii: print answers in ASCII and HEX


