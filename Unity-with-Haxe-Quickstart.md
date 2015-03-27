#Instructions for setting up Haxe in Unity 5.x (with flashdevelop)

##These instructions are for setting up haxe for use with Unity, but do not include the unihx set of compatibility libraries.

1. install flashdevelop and haxe  
NOTE: flashdevelop can automatically install haxe if you like, but you probably will need a recent development build of haxe instead of the stable release build. You can get this from the haxe nightly builds site http://hxbuilds.s3-website-us-east-1.amazonaws.com/builds/haxe/
1. Open a command prompt and run: haxelib hxcs
1. Create a new unity project
1. Create a new flashdevelop project of type haxe (empty project) in your unity project directory
1. Create a 'libs' subdirectory in the unity project directory
1. Copy UnityEditor.dll and UnityEngine.dll from %%UNITY_INSTALL_DIR%%\Editor\Data\Managed (UNITY_INSTALL_DIR is usually C:\Program Files\Unity)
1. Paste the two dlls into the libs subdirectory you just made in the unity project directory
1. Create a 'src' subdirectory in the unity project directory
1. Open flashdevelop project properties
1. Set platform to C#
1. On output tab, set output file to YOUR_PROJECT_NAME/Assets (or Assets/Standard Assets if in Unity 4.x)
1. On classpaths tab, add a classpath that points to the 'src' directory you just made
1. Go to compiler options tab
1. Set additional compiler options:  
`-net-lib libs/UnityEngine.dll`  
`-net-lib libs/UnityEditor.dll`  
`--macro addGlobalMetadata('*','@:nativeGen')`  
`MyBehaviour` (<-- name of the class you want to compile) 
1. Set directives:  
	`no-compilation`  
	`unity_std_target=Standard Assets`  
1. Add two text files called gmcs.rsp and smcs.rsp into your YOUR_PROJECT_NAME/Assets directory, with the following identical contents:  
`-nowarn:0109,0114,0219,0429,0168,0162`
1. Create the class you want in the src subdirectory of your unity project directory
1. Compiling in flashDevelop should compile generated C# code into your unity assets directory under a new Assets subfolder named src

##Compiling
Compile normally in FlashDevelop by pressing F8.  
When you go to unity, the generated C# code should automatically get compiled.  
You can add MonoBehaviour scripts (classes that extend MonoBehavior) that you write to GameObjects in the Unity Editor interface.

##Common errors
Be careful about the following issues:
	* setting breakpoints in monodevelop seems to make them go 'pink' and disabled, but this appears to be a side effect of the #line directives inserted into the C# code by the haxe compiler. You can disable these directives by adding a new directive `-D real-position` (just add `real-position` to the Directives in flashdevelop)
	* haxe does not allow 'look through' of static methods from superclasses, so calling static methods like `GameObject.Destroy` will need to be translated to Object.Destroy
	* C# generic syntax doesn't work the same in haxe, so `original.GetComponent<Camera>()` needs to be translated to `(original.GetComponent() : Camera)` if it's not being assigned to a variable of type `Camera`
	* C# arrays `T[]` become `NativeArray<T>` in haxe

##Compiling a DLL	
If you want to compile your generated C# code to a dll instead, and have that go to the unity assets folder, you can run the unity mono compiler via %%UNITY_INSTALL_DIR%%\Editor\Data\Mono\bin\gmcs.bat  
This may be desirable if you have hand written C# code that you don't want mingled with the C# code generated from your haxe code

##Your Code
Your MonoBehavior classes should look something like:
```	
import cs.NativeArray;
import unityengine.*;

@:nativeGen class MyBehaviour extends MonoBehaviour
{
	function Start():Void {}
	function Update():Void {}
}
```