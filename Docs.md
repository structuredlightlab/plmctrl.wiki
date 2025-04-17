This documentation is for the ```plmctrl``` C++ shared library. Function prototypes are defined [here](https://github.com/Windier/plmctrl/blob/main/plmctrl.h), and implementations [here](https://github.com/Windier/plmctrl/blob/main/plmctrl.cpp). The wrappers in other languages only call those functions with some simple error handling.

## StartUI
```C++
void StartUI(unsigned int number_of_frames)
```
Starts the UI display. Displays a texture on the second monitor
```C++ 
unsigned int number_of_frames
// is maximum number of frames to be stored in plmctrl's memory space, each frame contains 24 holograms
``` 
---

## StopUI
```C++
void StopUI()
```
Safetly stops the UI display.

---

## SetPLMWindowPos
```C++
void SetPLMWindowPos(int width, int height, int monitor, int x0, int y0)
```
Specifies the PLM window's size and the monitor in which to display. ```monitor = 0``` is your main monitor, as specified by the OS. ```monitor = 1``` is your second monitor.
```C++ 
int width
// PLM window width. For 0.67" PLM, width = 1358
int height
// PLM window height. For 0.67" PLM, width = 800
int monitor
// PLM monitor id. 0 = main monitor, 1 = secondary monitor
int x0
// x axis coordinate relative to your main monitor's top left corner
int y0
// y axis coordinate relative to your main monitor's top left corner
// (x0,y0) is the top-left corner coordinate of your PLM virtual display. 
// For example, if you have a main 1080p display and the PLM monitor is sitting on the right, 
// (x0,y0) = (1920, 0)

``` 
---
## InsertPLMFrame
```C++
void InsertPLMFrame(unsigned char* frame, unsigned long long num_frames, unsigned long long offset, int format)
```
Inserts ```num_frames``` bitpacked frames into plmctrl's display sequence, starting at position ```offset``` (zero-based indexing). ```frame``` is expected to be laid out in memory continously in row-major fashion. `format` is an integer to specify in which colour format `frame` is (R8G8B8A8 or R8G8B8).
```C++ 
unsigned char* frame
// is a pointer to the frame data to be inserted.
unsigned long long num_frames
// is the number of frames to insert.
unsigned long long offset
// is the offset where the frame should be inserted in `plmctrl`.
int format
// format specifier. format = 0: RGB, format = 1: RGBA. 8 bits per colour channel
``` 
---
## BitpackHolograms
```C++
bool BitpackHolograms(double* phase, unsigned char* frame, unsigned long long N, unsigned long long M, int num_holograms);
```
Bitpacks up to 24 ```N``` by ```M``` phase profiles into a single RGB ```frame```.
```C++ 
double* phase
// is a pointer to the phase data.
unsigned char* frame
// is a pointer to the memory space where the frame will be stored.
unsigned long long N
// is the number of rows in the phase profile (PLM width).
unsigned long long M
// is the number of columns in the phase profile (PLM height).
int num_holograms
// is the number of phase profiles (up to 24).
``` 
---
## BitpackHologramsGPU
```C++
bool BitpackHologramsGPU(double* phase, unsigned char* frame, unsigned long long N, unsigned long long M, int num_holograms);
```
Bitpacks up to 24 ```N``` by ```M``` phase profiles into a single RGB ```frame``` using DirectX 11 Compute Shaders.
```C++ 
double* phase
// is a pointer to the phase data.
unsigned char* frame
// is a pointer to the memory space where the frame will be stored.
unsigned long long N
// is the number of rows in the phase profile (PLM width).
unsigned long long M
// is the number of columns in the phase profile (PLM height).
int num_holograms
// is the number of phase profiles (up to 24).
``` 
---
## StartSequence
```C++
bool StartSequence(int number_of_frames)
```
Initiates a new sequence with the specified number of frames.
```C++ 
int number_of_frames
// The total number of frames in the sequence to be started
``` 
---
## StartSequence
```C++
bool StartSequence(int number_of_frames)
```
Initiates a new sequence with the specified number of frames. Returns ```true``` if the sequence is successfully started, ```false``` otherwise.
```C++ 
int number_of_frames
// The total number of frames in the sequence to be started
``` 
---
## SetPhaseMap
```C++
bool SetPhaseMap(int* new_phase_map)
```
Sets a new phase-level (16 levels) -> 2 by 2 binary encoding map. Affects how the hologram is encoded. This can be used to properly calibrate the PLM's lookup-table. Returns ```true``` if the phase map is successfully set, ```false``` otherwise.
```C++ 
int* new_phase_map
// Pointer to the new phase map data
``` 
---
## SetPLMWindowPos
```C++
void SetPLMWindowPos(int width, int height, int monitor)
```
Specifies the PLM window's size and the monitor on which to display it.

```C++ 
int width
// PLM window width in pixels
int height
// PLM window height in pixels
int monitor
// Monitor ID. Typically, 0 = main monitor, 1 = secondary monitor, etc. (parameter not working now)
``` 
---
## SetLookupTable
```C++
void SetLookupTable(double* phase)
```
Sets a new lookup table for the PLM -- 16 normalized phase values (0 to 1) relating mirror state to phase offset.

```C++ 
double* phase
// Pointer to the new lookup table data
``` 
---
## SetFrameSequence
```C++
bool SetFrameSequence(unsigned long long* sequence, unsigned long long length)
```
Sets a new frame sequence for the PLM. Returns ```true``` if the frame sequence is successfully set, ```false``` otherwise.

```C++ 
unsigned long long* sequence
// Pointer to the new frame sequence data
unsigned long long length
// The length of the frame sequence
``` 
---
## SetPLMFrame
```C++
bool SetPLMFrame(unsigned long long offset)
```
Sets the current PLM frame to the specified offset in the sequence. Returns ```true``` if the frame sequence is successfully set, ```false``` otherwise.

```C++ 
unsigned long long offset
// The offset of the frame to be set as the current frame
``` 



