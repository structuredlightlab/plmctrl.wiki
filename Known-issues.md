![Warning](https://img.shields.io/badge/Page%20under%20construction%20-yellow)

As this library is currently under active development, some rough edges are expected. Here are some that I spotted myself:

* Second Monitor Disappearing or losing framerate lock
   * The secondary screen is rendered when `StartUI(int monitor_id)` is called, which opens a fullscreen window on the second monitor. However, the screen may disappear or lose its PLM framerate lock if any other window intersects with it. If this happens, you can simply call StartUI again to restore the display. I usually set my main monitor to have a different frequency (75 Hz) to the PLM's display (~59.97 Hz) such that it's obvious looking at the Debug Panel that the framerate is not locked at the PLM's refresh rate. In this case, calling `StartUI(int monitor_id)` locks it again.

* Monitor selection
   * The `monitor_id` argument in `StartUI(int monitor_id)` is currently non-functional. Monitor selection is currently hardcoded to the second monitor as identified by Windows' display settings.

* Library not loading
   * There may be issues loading the library if its dependencies are missing. You can check the dependencies of `plmctrl.dll` using [this tool](https://github.com/lucasg/Dependencies). I plan to include all necessary dependencies in a future release, so the only thing that you'll need is `plmctrl.dll` and `plmctrl.h`.