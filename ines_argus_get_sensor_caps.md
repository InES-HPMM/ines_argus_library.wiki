## struct SensorCapabilties ines_argus_get_sensor_caps(int device, int mode);
### Functionality
Gets the sensor capabilities of the chosen camera device in the specified mode

### Parameters
**[int device]** Defines the camera from wich the sensor capabilities shoul be read.

**[int mode]** Defines the mode of the camera.

### Return values
**[struct SensorCapabilties]** the sensor capabilities of the chosen configuration
### SensorCapabilties struct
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
