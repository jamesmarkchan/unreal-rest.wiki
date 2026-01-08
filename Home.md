# notes on creating rest interface in unreal

## configuration

1. create new c++ project in d:\git\<proj>

2. build > verify no errors

3. modify <project>.cpp to:

```
#include "Apple.h"
#include "Modules/ModuleManager.h"
#include "Engine/Engine.h"

class FAppleModule : public FDefaultGameModuleImpl
{
public:
	virtual void StartupModule() override
	{
		// This runs when the module loads
		UE_LOG(LogTemp, Warning, TEXT("========================================"));
		UE_LOG(LogTemp, Warning, TEXT("   APPLE C++ MODULE LOADED SUCCESSFULLY   "));
		UE_LOG(LogTemp, Warning, TEXT("========================================"));

		if (GEngine)
		{
			GEngine->AddOnScreenDebugMessage(-1, 15.0f, FColor::Green, TEXT("Apple C++ Code Active!"));
		}
	}

	virtual void ShutdownModule() override
	{
		// Clean up code if needed
	}
};

// Change the second parameter here to use your new class FAppleModule
IMPLEMENT_PRIMARY_GAME_MODULE( FAppleModule, Apple, "Apple" );
```
4. modify <project>.Build.cs to include: "RemoteControl", "AssetRegistry", "RemoteControlPreset"
example:
```
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore",
            "RemoteControl", "AssetRegistry", "RemoteControlPreset" });
```

## cleaning and rebuilding

1. delete:

- `.vs`
- `Binaries`
- `Intermediate`
- `DerivedCacheData`
- `<projectname>.sln`

2. r. click `.uproject` and select **Generate Visual Studio project files**


