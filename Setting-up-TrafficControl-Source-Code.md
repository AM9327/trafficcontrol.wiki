## Setup IntelliJ Idea On Mac for Intel & ARM Chips

**This Wiki will only work for Minecraft Forge 1.12.2 Version: 14.23.5.2820**              
> 
**Step 1.** Download here to get started: [Installer for Minecraft Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-installer.jar)
and
[MDK for IntelliJ Client](https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2820/forge-1.12.2-14.23.5.2820-mdk.zip)
>

**Step 2.** Set up IntelliJ IDEA Community Edition; keep in mind only version [2020.2.4 - macOS (dmg)](https://download.jetbrains.com/idea/ideaIC-2020.2.4.dmg) will work! This is because they stopped supporting Gradel and Minecraft 1.12.2 for newer versions of IntelliJ. Also, this version does not have native ARM support but still works completely fine! What happens if I use a newer version of IntelliJ? Then you'll get Gradel Error when building the 1.12 project.

**Step 3.** Setting up Java Open JDK. First, you must be running Java 8; any newer version, such as 17, will not work for an older version of Minecraft on version 1.15 and below. If you already have a newer version of Java installed on your Mac, you can switch versions without uninstalling it. First, check your version by typing `java -version` in the Terminal to see what current version is running.
```
java -version
```
To see all the Java(s) currently installed on your computer, you can check by typing `/usr/libexec/java_home -V` in Terminal. If you do not have a similar version, such as `openjdk version "1.8.0_372"` you'll have to download Open JDK 8 for macOS x64. ARM is unavailable, but it will run just fine once again! [Link](https://adoptium.net/temurin/archive/?version=8)
```
/usr/libexec/java_home -V
``` 
If you need Java 8, go ahead and install it, it is a pretty simple setup. Next, we need to pick Java 8 to be the default version on MacOS and then type it in Terminal: (**Note Version May Very** Example: `1.8.0_372`)
```
export JAVA_HOME=`/usr/libexec/java_home -v 1.8.0_372`  
```
Or you can specify just the major version, like:
```
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
```
If you are ever having issues or want to play it safe to get your Java version to switch, you can also do this extra step:
```
nano ~/.zshrc
```
Then add these lines:
```
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8.0)

jenv enable-plugin export
jenv enable-plugin maven
```
Press control(^) + X, then press Y to save and exit. After that type `java -version`, and you can do `echo $JAVA_HOME` to see the install location. This will check whether Java 8 `openjdk version "1.8.0_372"` or a similar Java JDK 8 build is installed correctly. 
```
echo $JAVA_HOME
java -version
```

**Step 4.** Once you have downloaded the `forge-1.12.2-14.23.5.2820-mdk.zip` should be in your downloads folder for the version that you plan on using. Right-click the folder and rename it to something more recognizable (Example: TrafficControl-1.0.0). Also, if you do not like where the current location is for your Dev folder, then feel free to move it now. In your Finder, right-click the file name you renamed and open it in the terminal. 
<img width="1094" alt="Screenshot 2023-05-10 at 7 15 39 PM" src="https://github.com/AM9327/trafficcontrol/assets/44816711/e7f86798-af04-4887-8e93-7782a6d86bfa">

In this case, we will use the same directory where your "gradlew" file is located. In terminal type: `./gradlew build`
After that, it'll set up the Workspace. Or you can import build.gradle as a gradle project instead. 

**Step 5.** Setting up PAT (Personal Access Token) for your dependencies. If you did not know TrafficControl requires a few mods. 
1. Go to your GitHub account's Settings page.
2. Click on Developer settings in the sidebar, then click on Personal access tokens.
3. You can use either Fine-grained tokens (Beta) or Tokens (classic) to create a personal access token. Fine-grained tokens (Beta) offer more granular permissions and control over your access token, while Tokens (classic) are the original way to create personal access tokens. It's up to your preference which one to use, but I recommend using Fine-grained tokens (Beta) if it's available. Once you decide which one, click the "Generate new token button".
4. Give your token a descriptive name and choose the desired permissions. You need to make permission at least "read:packages" under "repository access" for it to work. The Token name is a label for your personal access token, so you can give it any name you want that will help you identify it later. For example, you could name it "Maven access token for Traffic Control Mod" or something similar.
5. Click on Generate token.
6. The generated token will be displayed on the next page. Be sure to copy it, as you won't be able to see it again.
Once you have generated the token, you can use it as your maven password in your gradle.properties file.

Note that you should treat your PAT with the same level of security as your password, as it provides access to your GitHub account and repositories. Also, you should never share this token with anyone else!

There should be a folder called .gradle in your Finder Home main directory. (Macintosh HD -> Users -> {MacUserName} aka Home)
In that folder, create a file called gradle.properties. 
Then you'll do this:
```
mavenUser=[github username]
mavenPassword=[github PAT]
```
Save the file and copy and paste it into your Dev folder too.

**Step 5** You'll need to make a libs folder in your working directory and put the required .jars in it for `TrackAPI`, `Universal Mod Core` `Immersive Railroading` Except for OpenComputers, which will download automatically due to the build.gradle file, which is covered by PAT. We will cover all the dependencies in the future, so you do not need to add them later in the line.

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
