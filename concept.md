## Procedure of using the library

The following procedure must be followed to start and stop the library correctly.You only have to take care of the camera settings and, if used, the callback function.

1. Initialize Argus by calling the function [[ines_argus_init()|ines_argus_init]].
2. Get information about the available cameras. With the function [[ines_argus_get_num_device()|ines_argus_get_num_device]] you can get the number of available camera devices. With the functions [[ines_argus_get_sensor_caps()|ines_argus_get_sensor_caps]] and [[ines_argus_print_sensor_caps|ines_argus_print_sensor_caps]], the supported camera settings can be read out and, if necessary, printed out.
3. Use the gained information about the cameras and add them, depending on the application, with the following functions:
  * [[ines_argus_add_cam()|ines_argus_add_cam]]
  * [[ines_argus_add_sync_cam()|ines_argus_add_sync_cam]]
  * [[ines_argus_add_sync_recorder()|ines_argus_add_sync_recorder]]
4. Start all cameras with the function [[ines_argus_start()|ines_argus_start]].
5. After you are done, stop all cameras with the function [[ines_argus_stop()|ines_argus_stop]].
6. Clean everything up with the function [[ines_argus_destroy()|ines_argus_destroy]].
