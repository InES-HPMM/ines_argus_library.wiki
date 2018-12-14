# Functions of the InES Argus Library

## ines_argus_init()
Initalizes the Argus camera provider. This is the first function that must be called.
[[link|ines_argus_init]]

---
## ines_argus_get_num_device()
Gets the number of available camera devices.
[[link|ines_argus_get_num_device]]

---
## ines_argus_get_sensor_caps()
Gets the sensor capabilities of the chosen camera device in the specified mode.
[[link|ines_argus_get_sensor_caps]]

---
## ines_argus_print_sensor_caps()
Prints all the capabilities of the chosen camera device for all available modes.
[[link|ines_argus_print_sensor_caps]]

---
## ines_argus_add_cam()
Adds a unsynchronized camera and passes it to a buffer consumer. Each consumed frame gets passed to the defined callback function. The pixel format of the frames is uyvy422.
[[link|ines_argus_add_cam]]

---
## ines_argus_add_sync_cam()
Adds a synchronized camera to a common buffer consumer. All cameras added with this function are consumed synchronously (within one frame duration). Each consumed frame gets passed to the respective callback function. The pixel format of the frames is uyvy422.
[[link|ines_argus_add_sync_cam]]

---
## ines_argus_add_sync_recorder()
Adds multiple synchronized cameras to a common consumer. All consumed frames are stored in a h264 encoded file. The frames are synchronous within one frame duration. This function must only be called once and can be used again after calling ines_argus_destroy(). All added cameras have the same option. The recording starts if the function ines_argus_start() gets called.
[[link|ines_argus_add_sync_recorder]]

---
## ines_argus_start()
Starts all added cameras and its consumers.
[[link|ines_argus_start]]

---
## ines_argus_stop()
Stopps all added cameras and its consumers.
[[link|ines_argus_stop]]

---
## ines_argus_destroy()
Removes all added camera and its consumers to clean up (has to be called before exiting application).
[[link|ines_argus_destroy]]

---
