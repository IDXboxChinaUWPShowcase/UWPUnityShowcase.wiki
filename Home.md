Welcome to the XSAPI Unity Plugin wiki!

This plugin is based on [xbox-live-unity-plugin](https://github.com/Microsoft/xbox-live-unity-plugin) to support [Creators Program](https://www.xbox.com/developers/creators-program/) and **[ID@Xbox](https://www.xbox.com/developers/id)** program.

In this plugin, we used [xbox-live-api](https://github.com/Microsoft/xbox-live-api) instead of the original Xbox Live libraries (e.g. Microsoft.Xbox.Services.*.CSharp.dll), so that we can use achievements and some other features that is not supported in Xbox Live Creators Program. However, as we used WinRT APIs, there will be no placeholder data when playing in the editor.

This plugin is still under developing. For now, it only demonstrates SignIn and Profile, Stats, Leaderboards and Achievements. Developers can refer to this plugin and develop your own implementation.

## Unity plugin file structure

The Unity Plugin is broken into the following parts:

* **Assets** contains the Unity project content.
  * **Xbox Live** contains the actual plugin assets that are included in the published `.unitypackage`.
    * **Editor** contains scripts that provide the basic Unity configuration UI and processes the projects during build.
    * **Examples** contains a set of simple scene files that show how to use the various prefabs and connect them together. For how to use these scenes, please refer to [Develop in Unity](https://docs.microsoft.com/zh-cn/windows/uwp/xbox-live/get-started-with-creators/develop-creators-title-with-unity).

      > **Note:** *Main.unity* scene is used as a scenario sample. For more details, see [[Scenario Sample]].
    * **Images** is a small set of images that are used by the prefabs.
    * **Libs** is where the Microsoft Xbox Live Service API (XSAPI) libraries stored.
    * **Prefabs** contains various [Unity prefab](https://docs.unity3d.com/Manual/Prefabs.html) objects that implement Xbox Live functionality.
    * **Scripts** contains all of the code files that actually call the Xbox Live APIs from the prefabs. This is a great place to look for examples about how to properly call the Xbox Live APIs.
    * **Tools/AssociationWizard** contains the Xbox Live Association Wizard, used to pull down application configuration from the [Windows Dev Center](https://developer.microsoft.com/windows) for use within Unity.