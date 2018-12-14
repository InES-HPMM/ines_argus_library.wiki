## int ines_argus_add_sync_cam(struct CameraOptions options, void (*callback)(void *, uint32_t, uint32_t, uint32_t), int *cameraIndexes, int camera_count);

### Functionality
Adds a synchronized camera to a common buffer consumer. All cameras added with this function are consumed synchronously (within one frame duration). Each consumed frame gets passed to the respective callback function. The pixel format of the frames is uyvy422.

### Parameters
**[struct CameraOptions options]** Options to configure the camera.


**[void (\* callback)(void \*, uint32_t, uint32_t, uint32_t, uint32_t)]** Callback function that gets called if a plane buffer of this camera device was decoded. The parameters of the callback function are numBuf, lineWidth, height and pitch.

_numBuf_: Number of buffers that are getting delivered. This equals the number of cameras that are added to the consumer.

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
**[uint32_t\* cameraIndices]** The indices of the cameras to be added. **Every camera can only be added once (can't already be in use)**.

**[uint32_t cameraIndex]** The camera to be added. Can only be added once (can't already be in use).

**[uint32_t sensorMode]** Selected sensor Mode.

**[uint64_t exposureTime]** Selected exposure time in **ns**. If set to 0 the default value of the camera is chosen.

**[float analogGain]** Selected analog gain. If set to 0 the default value of the camera is chosen.

**[uint64_t frameDuration]** Selected frame duration in **ns**. If set to 0 the default value of the camera is chosen.

**[uint32_t verbose]** Enables the verbose mode.

**[float opticalBlack[4]]** Configuration for the optical black mode.

**[uint32_t opticalBlackEnable]** Enables the optical black configuration **if set to 1** (overwrites the default values with the opticalBlack values).

**[uint32_t bitrate]** Bitrate of the h264 encoding. **Not used for this function.**

**[char\* fileName]** output file name of the h264 encoded video. **Not used for this function.**

### Principle
By calling the ines_argus_add_sync_cam() function, the specified camera device is added to a common buffer consumer. This consumer also handles every other camera device added by this function. You have to implement and pass a callback function that handles the decoded planes. A plane is an element of a uyvy422 frame. The parameters of the callback function defines the size of the current frame. The lineWidth defines how many Bytes are used per line. The pitch indicates the Offset between the lines. This is necessary because the buffers are 256 Byte aligned. The height is the height of the buffer.

#### Example callback function
This example shows how the planes could be written to a file. This example should only show the principle of the callback function. Writing raw data to a file is not recommended due to high data volume. This example stores the buffers one after the other in a file. This results in a video where all the cameras are stacked on top of each other.

```C
void callback_sync(void **buf, uint32_t numBuf, uint32_t lineWidth, uint32_t height, uint32_t pitch)
{
    uint8_t * p;
    FILE *pFile;

    printf("callback_sync ----->   numBuf = %d  lineWidth = %d  height = %d pitch = %d\n", numBuf, lineWidth, height, pitch);

    pFile = fopen("uyvymerge.raw", "a");
    if (!pFile){
        printf("could not open file\n");
        return;
    }

    for(uint32_t i=0; i<numBuf; i++){
        for(uint32_t r = 0; r < height; r++){
            p = (uint8_t*)buf[i] + r*pitch;
            fwrite(p, 1, lineWidth, pFile);
        }
    }
    fclose(pFile);
}
```
