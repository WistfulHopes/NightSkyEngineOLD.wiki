To get started with the Night Sky Engine, you have to compile the project. The recommended way of downloading the engine is by cloning the repo. If you are new to using Git, I recommend using [GitHub Desktop](https://desktop.github.com/). Then, click on the green Code button, and click on "Open with GitHub Desktop".

<img src="https://user-images.githubusercontent.com/9942055/192693614-05b9db8a-a422-4f8b-824f-17f614edf962.png" width=300>

## Compiling the engine

Requirements to compile the engine are Unreal Engine 5.0.3 and Visual Studio. The version of Visual Studio must be at least 2019. Visual Studio can be downloaded from [this link](https://visualstudio.microsoft.com/).

Unreal Engine requires some setting tweaking when installing Visual Studio. You can read more about it [here](https://docs.unrealengine.com/5.0/en-US/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine/).

To generate Visual Studio project files, right click on FighterEngine.uproject, and click on "Generate Visual Studio project files".

<img src="https://user-images.githubusercontent.com/9942055/192694243-315da128-d704-49f7-be91-2d526c3a4661.png" width=300>

Once this step is complete, you may open "FighterEngine.sln" with Visual Studio. Once it is open, the engine can be compiled by pressing Ctrl+B.