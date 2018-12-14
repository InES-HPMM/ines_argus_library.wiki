## int ines_argus_add_cam(struct CameraOptions options, void (*callback)(void *, uint32_t, uint32_t, uint32_t));
### Functionality
Adds a unsynchronized camera and passes it to a buffer consumer. Each consumed frame gets passed to the defined callback function. The pixel format of the frames is uyvy422.

### Parameters
**[struct CameraOptions options]** Options to configure the camera.

**[void (\*callback)(void \*, uint32_t, uint32_t, uint32_t)]** Callback function that gets called if a plane buffer was decoded. The parameters of the callback function are lineWidth, height and pitch.

_lineWidth_: Number of bytes per line.

_height_: Height of the buffer (same as height of the image).

_pitch_: Offset between each line (necessary because the buffers are 256 Byte aligned);

### Return values
**[int]** Returns 0 if successful.

### CameraOptions struct
The CameraOptions struct includes the configuration for the camera device. All the options have to be within the range that is defined by the camera and the selected mode (watch [[ines_argus_get_sensor_caps|ines_argus_get_sensor_caps]]).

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

**[uint32_t\* cameraIndices]** The indices of the cameras to be added. **Every camera can only be added once (can't already be in use). Only one camera should be added with this function at the same time**.

**[uint32_t cameraCount]** Numbers of cameras that should be added. Equals the array size of cameraIndices. **Only one camera should be added with this function at the same time**.

**[uint32_t sensorMode]** Selected sensor Mode.

**[uint64_t exposureTime]** Selected exposure time in **ns**. If set to 0 the default value of the camera is chosen.

**[float analogGain]** Selected analog gain. If set to 0 the default value of the camera is chosen.

**[uint64_t frameDuration]** Selected frame duration. **should always be set**.

**[uint32_t verbose]** Enables the verbose mode.

**[float opticalBlack[4]]** Configuration for the optical black mode.

**[uint32_t opticalBlackEnable]** Enables the optical black configuration **if set to 1** (overwrites the default values with the opticalBlack values).

**[uint32_t bitrate]** Bitrate of the h264 encoding. **Not used for this function.**

**[char\* fileName]** output file name of the h264 encoded video. **Not used for this function.**

### Principle
By calling the ines_argus_add_cam() function, the specified camera device is added to a new buffer consumer. This consumer is in no relation to other consumer and thus not synchronized. You have to implement and pass a callback function that handles the consumed frames. The pixel format of thre frames is UYVY422. The parameters of the callback function defines the size of the current plane. The lineWidth defines how many Bytes are used per line. The pitch indicates the Offset between the lines. This is necessary because the buffers are 256 Byte aligned. The height is the height of the buffer. Only one camera should be added at one time because

#### Example callback function
This example shows how the planes could be written to a file. This example should only show the principle of the callback function. Writing raw data to a file is not recommended due to high data volume.
```C
void callback(void *buf, uint32_t lineWidth, uint32_t height, uint32_t pitch)
{
    printf("callback ----->   lineWidth = %d  height = %d pitch = %d\n", lineWidth, height, pitch);
    uint8_t * p;
    FILE *pFile;

    pFile = fopen("yuv420output_1.raw", "a");
    if (!pFile){
        return;
    }

    //write data to file
    for(uint32_t r = 0; r < height; r++){
        p = (uint8_t*)buf + r*pitch;
        fwrite(p, 1, lineWidth, pFile);
    }

    fclose(pFile);
}
```
