## Setup IntelliJ Idea On Mac for Intel & ARM Chips

**This WiKI will only work for Minecraft Forge 1.12.2 Version: 14.23.5.2820**              
> 
Download here to get started: [Installer for Minecraft Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-installer.jar)
and
[MDK for IntelliJ Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-mdk.zip)
>

Step up IntelliJ IDEA Community Edition; keep in mind only version [2020.2.4 - macOS (dmg)](https://download.jetbrains.com/idea/ideaIC-2020.2.4.dmg) will work! This is because they stopped supporting Gradel and Minecraft 1.12.2 for newer versions of IntelliJ. Also, this version does not have native ARM support but still works completely fine!

Once you have downloaded the `forge-1.12.2-14.23.5.2820-mdk.zip` should be in your downloads folder (Macintosh HD -> Users -> <username> -> Downloads) for the version that you plan on using, go to the same directory as your "gradlew" file, right-click the file and rename it to something more recognizable (Example: TrafficControl-1.0.0). In your Finder, right-click the name of the file you renamed and open it in the 
<img width="891" alt="Screenshot 2023-05-10 at 7 10 03 PM" src="https://github.com/AM9327/trafficcontrol/assets/44816711/a0aed239-3a3e-4dc0-9a0b-94c99e7f764f">
terminal.

Type:

gradlew.bat setupDecompWorkspace eclipse
Or if you're running with Intellij Idea (Which I recommend):

gradlew.bat setupDecompWorkspace idea
After that, it'll set up the Workspace as well as the correct coding software package that you wish to be using.
***

## Setup IntelliJ Idea On Windows for Intel & ARM Chips

**This WiKI will only work for Minecraft Forge 1.12.2 Version: 14.23.5.2820**                 

> 
Download here to get started: [Installer for Minecraft Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-installer.jar)
and
[MDK for IntelliJ Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-mdk.zip)
>

Step up IntelliJ IDEA Community Edition; keep in mind only version [2020.2.4 - Windows x64 (exe)](https://download.jetbrains.com/idea/ideaIC-2020.2.4.exe) will work! This is because they stopped supporting Gradel and Minecraft 1.12.2 for newer versions of IntelliJ. Also, this version does not have native ARM support but still works completely fine!
