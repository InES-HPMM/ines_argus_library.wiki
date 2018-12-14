## int ines_argus_add_sync_recorder(struct CameraOptions options, int *cameraIndices, int cameraCount);

### Functionality
Adds multiple synchronized cameras to a common consumer. All consumed frames are stored in a h264 encoded file. The frames are synchronous within one frame duration. This function must only be called once and can be used again after calling ines_argus_destroy(). All added cameras have the same option. The recording starts if the function [[ines_argus_start()|ines_argus_start]] gets called.

### Parameters
**[struct CameraOptions options]** Options to configure the camera.

**[int \*cameraIndices]** Vector of the cameras to be added. Every camera can only be used once and can't be already in use.

**[int cameraCount]** Number of added cameras. Must match size of cameraIndices.

### Return values
**[int]** Returns 0 if successful.

### CameraOptions struct
The CameraOptions struct includes the configuration for the camera devices. All the options have to be within the range that is defined by the camera and the selected mode (watch [[ines_argus_get_sensor_caps|ines_argus_get_sensor_caps]]).

```C
struct CameraOptions {
    uint32_t*   cameraIndices = 0;
    uint32_t    cameraCount = 1;
    uint32_t    sensorMode = 0;
    uint64_t    exposureTime = 0;
    float       analogGain = 0;
    uint64_t    frameDuration = 0;
    uint32_t    verbose = 0;
    float       opticalBlack[4] = {0,0,0,0};
    uint32_t    opticalBlackEnable = 0;
    uint32_t    bitrate = 0;
    char*       fileName = 0;
};
```
**[uint32_t\* cameraIndices]** The indices of the cameras to be added. **Every camera can only be added once (can't already be in use)**.

**[uint32_t cameraIndex]** Is ignored by this function, because multiple cameras are added with the same options.

**[uint32_t sensorMode]** Selected sensor Mode.

**[uint64_t exposureTime]** Selected exposure time in **ns**. If set to 0 the default value of the camera is chosen.

**[float analogGain]** Selected analog gain. If set to 0 the default value of the camera is chosen.

**[uint64_t frameDuration]** Selected frame duration in **ns**. If set to 0 the default value of the camera is chosen.

**[uint32_t verbose]** Enables the verbose mode.

**[float opticalBlack[4]]** Configuration for the optical black mode.

**[uint32_t opticalBlackEnable]** Enables the optical black configuration **if set to 1** (overwrites the default values with the opticalBlack values).

**[uint32_t bitrate]** Bitrate of the h264 encoding.

**[char\* fileName]** output file name of the h264 encoded video.
