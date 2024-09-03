![Warning](https://img.shields.io/badge/Page%20under%20construction%20-yellow)

As this library is currently under active development, some rough edges are expected. Here's some that I spotted myself:

* Second Monitor Disappearing
   * The secondary screen is rendered when `StartUI(int monitor_id)` is called, which opens a fullscreen window on the second monitor. However, the screen may disappear if any other window intersects with it. If this happens, you can simply call StartUI again to restore the display.

* Monitor selection
   * The `monitor_id` argument in `StartUI(int monitor_id)` is currently non-functional. Monitor selection is currently hardcoded to the second monitor as identified by Windows' display settings.

* Frame drops
   * The system runs smoothly at 720 Hz, but I've noticed occasional frame drops at 1.44 kHz. It’s unclear whether this issue is hardware-related (PLM or camera) or software-related (PLMCtrl). I've recently pushed some changes to the code that have significantly improved the speed of copying the bitpacked hologram buffer from the CPU to the GPU. I’ll be testing soon to see if this resolves the issue.

* Library not loading
   * There may be issues loading the library if its dependencies are missing. You can check the dependencies of `plmctrl.dll` using [this tool](https://github.com/lucasg/Dependencies). I plan to include all necessary dependencies in a future release, so the only thing that you'll need is `plmctrl.dll` and `plmctrl.h`.