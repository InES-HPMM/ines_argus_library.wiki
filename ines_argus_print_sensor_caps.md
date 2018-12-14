## int ines_argus_print_sensor_caps(int device);
### Functionality
Prints all the capabilities of the chosen camera device for all available modes.
### Parameters
**[int device]** Defines the camera from wich the sensor capabilities should be printed.
### Return values
**[int]** Returns 0 if successful.
### SensorCapabilties struct
The struct SensorCapabilties defines all printed capabilities
```C
struct SensorCapabilties{
    uint32_t    height;
    uint32_t    width;
    uint64_t    minExposureTime;
    uint64_t    maxExposureTime;
    uint64_t    minFrameDuration;
    uint64_t    maxFrameDuration;
    float       minAnalogGain;
    float       maxAnalogGain;
};
```
**[uint32_t height]** Height of the video in **pixels**.

**[uint32_t width]** Width of the video in **pixels**.

**[uint64_t minExposureTime] ... [uint64_t maxExposureTime]** Possible exposure time range in **ns**.

**[uint64_t minFrameDuration] ... [uint64_t maxFrameDuration]** Possible frame Duration range in **ns**.

**[float minAnalogGain] ... [float maxAnalogGain]** Possible analog gain range of the video device.
