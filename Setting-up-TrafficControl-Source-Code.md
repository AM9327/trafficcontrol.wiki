## Setup IntelliJ Idea On Mac for Intel & ARM Chips

**This Wiki will only work for Minecraft Forge 1.12.2 Version: 14.23.5.2820**              
> 
**Step 1.** Download here to get started: [Installer for Minecraft Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-installer.jar)
and
[MDK for IntelliJ Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-mdk.zip)
>

**Step 2.** Set up IntelliJ IDEA Community Edition; keep in mind only version [2020.2.4 - macOS (dmg)](https://download.jetbrains.com/idea/ideaIC-2020.2.4.dmg) will work! This is because they stopped supporting Gradel and Minecraft 1.12.2 for newer versions of IntelliJ. Also, this version does not have native ARM support but still works completely fine!

**Step 3.** Once you have downloaded the `forge-1.12.2-14.23.5.2820-mdk.zip` should be in your downloads folder (Macintosh HD -> Users -> {MacUserName} -> Downloads) for the version that you plan on using. Right-click the folder and rename it to something more recognizable (Example: TrafficControl-1.0.0). In your Finder, right-click the file name you renamed and open it in the 
terminal.
<img width="1094" alt="Screenshot 2023-05-10 at 7 15 39 PM" src="https://github.com/AM9327/trafficcontrol/assets/44816711/e7f86798-af04-4887-8e93-7782a6d86bfa">

In this case, we will use the same directory where your "gradlew" file is located. In terminal type: `./gradlew build`
After that, it'll set up the Workspace.

**Step 4.** Setting up Java JDK.
***

## Setup IntelliJ Idea On Windows for x64 & ARM Chips

**This WiKI will only work for Minecraft Forge 1.12.2 Version: 14.23.5.2820**                 

> 
**Step 1.** Download here to get started: [Installer for Minecraft Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-installer.jar)
and
[MDK for IntelliJ Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-mdk.zip)
>

**Step 2.** Set up IntelliJ IDEA Community Edition; keep in mind only version [2020.2.4 - Windows x64 (exe)](https://download.jetbrains.com/idea/ideaIC-2020.2.4.exe) will work! This is because they stopped supporting Gradel and Minecraft 1.12.2 for newer versions of IntelliJ. Also, this version does not have native ARM support but still works completely fine! 

gradlew.bat setupDecompWorkspace idea
