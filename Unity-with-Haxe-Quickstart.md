#Instructions for setting up Haxe in Unity 5.x (with flashdevelop)

##These instructions are for setting up haxe for use with Unity, but do not include the unihx set of compatibility libraries.

1. install flashdevelop and haxe
NOTE: flashdevelop can automatically install haxe if you like, but you probably will need a recent development build of haxe instead of the stable release build. You can get this from the haxe nightly builds site http://hxbuilds.s3-website-us-east-1.amazonaws.com/builds/haxe/
1. open a command prompt and run: haxelib hxcs
1. create a new unity project
1. create a new flashdevelop project of type haxe (empty project) in your unity project directory
1. create a 'libs' subdirectory in the unity project directory
1. copy UnityEditor.dll and UnityEngine.dll from %%UNITY_INSTALL_DIR%%\Editor\Data\Managed (UNITY_INSTALL_DIR is usually C:\Program Files\Unity)
1. paste the two dlls into the libs subdirectory you just made in the unity project directory
1. create a 'src' subdirectory in the unity project directory
1. open flashdevelop project properties
1. set platform to C#
1. on output tab, set output file to YOUR_PROJECT_NAME/Assets (or Assets/Standard Assets if in Unity 4.x)
1. on classpaths tab, add a classpath that points to the 'src' directory you just made
1. go to compiler options tab
1. set additional compiler options:
	-net-lib libs/UnityEngine.dll
	-net-lib libs/UnityEditor.dll
	--macro addGlobalMetadata('*','@:nativeGen')
	MyBehaviour (<-- name of the class you want to compile)
1. set directives:
	no-compilation
	unity_std_target=Standard Assets
1. create the class you want in the src subdirectory of your unity project directory
1. compiling in flashDevelop should compile generated C# code into your unity assets directory under a new Assets subfolder named src
1.when you go to unity, the generated C# code should automatically get compiled
1. you can add MonoBehaviour scripts (classes that extend MonoBehavior) that you write to GameObjects in the Unity Editor interface

##Common errors
be careful about the following issues:
	1) haxe does not allow 'look through' of static methods from superclasses, so calling static methods like `GameObject.Destroy` will need to be translated to Object.Destroy
	2) C# generic syntax doesn't work the same in haxe, so `original.GetComponent<Camera>()` needs to be translated to `(original.GetComponent() : Camera)` if it's not being assigned to a variable of type `Camera`
	3) C# arrays `T[]` become `NativeArray<T>` in haxe

##Compiling a DLL	
if you want to compile your generated C# code to a dll instead, and have that go to the unity assets folder, you can run the unity mono compiler via
%%UNITY_INSTALL_DIR%%\Editor\Data\Mono\bin\gmcs.bat
this may be desirable if you have hand written C# code that you don't want mingled with the C# code generated from your haxe code

##Your Code
your class should look something like:
```	
import cs.NativeArray;
import unityengine.*;

@:nativeGen class MyBehaviour extends MonoBehaviour
{
	function Start():Void {}
	function Update():Void {}
}
```