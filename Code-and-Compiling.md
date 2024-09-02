![Warning](https://img.shields.io/badge/Page%20under%20construction%20-yellow)

The code we provide is a C++ program that compiles into a shared library (.dll) that can be used in virtually any other programming language. We also provide wrappers for LabVIEW, MATLAB, Python, and C++ itself. A Visual Studio 2022 solution can be found [here].(https://github.com/structuredlightlab/plmctrl/blob/main/plmctrl.sln) 

The code uses Dear ImGui for handling graphics API calls and setting up a graphical user interface.

## Dependencies
* [Dear ImGui](https://github.com/ocornut/imgui)
* [hidapi](https://github.com/libusb/hidapi)

## Frame-Pacing
Frame pacing is essential for this application
Vertical Synchronization
Back Buffer, Front Buffer
