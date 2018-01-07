Clone the repository and enjoy modding and expanding the game.
WOF2 is based on [MOGRE](http://wiki.ogre3d.org/MOGRE) (C# port of OGRE 3D graphics engine). Unfortunately it is no longer developed.
Here's what you need if you want to contribute:
1. Start your Windows (7, 8, 10). Someone made a Wine port of the game for Linux, but I'm aware only of Windows as a stable development environment.
2. Install .NET Framework 3.5 or newer. Make sure you are running reasonable DirectX version. 
3. Open WoF.sln with your favourite IDE. Tested with: Visual Studio (2013 and 2015 but should work with newer releases), [SharpDevelop](http://www.icsharpcode.net/OpenSource/SD/Default.aspx).
4. Change and develop the game!
5. Compile the project. All the essential files and executables should be now under the Release directory.
5. Install [InnoSetup](http://www.jrsoftware.org/isdl.php) for packaging the installer (tested with v5.5.5 unicode). Best pick the QuickStart Pack which includes the Editor.
6. Start InnoSetup and open Setup projects\InnoSetup\wof.iss
7. Build the installer with InnoSetup. 
8. Test! If you are satisfied with your contribution submit a pull request for review. All reasonable mods and expansions will be posted to [www.wingsoffury2.com](https://www.wingsoffury2.com)

That's it!


