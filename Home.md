# notes on creating rest interface in unreal

## install vs community 2022

workloads
1. .NET desktop development
2. Game development w c++
    - Windows 11 SDK
    - Unreal Engine Installer
3. Desktop development w c++

individual components:
1. .NET 6.0 Runtime
2. .NET SDK

critical msvc version fix
1. MSVC v143 - VS 2022 C++ x64/x86 build tools (v14.38-17.8)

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

## verify plugin requirement in .uproject

```
"Plugins": [
    {
        "Name": "RemoteControl",
        "Enabled": true
    }
]
```

## add camera via editor

1. go to Place Actors and search for Camera
2. Drag into scene
3. Details Panel > search Tags.
4. add tag called RestCamera
5. c++ can find this camera with `UGameplayStatics::GetAllActorsWithTag`

## expose method

create class `RestServiceManager` that inherits from `AActor`

in `RestServiceManager.h`

```
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "AAppleRestManager.generated.h"

UCLASS()
class APPLE_API ARestManager : public AActor
{
	GENERATED_BODY()

public:
    UFUNCTION(BlueprintCallable, Category = "Service")
    void TriggerRemoteAction(FString Payload);
};
```

in `RestServiceManager.cpp`
```
void ARestServiceManager::TriggerRemoteAction(FString Payload)
{
    UE_LOG(LogTemp, Warning, TEXT("Python sent us: %s"), *Payload);
    // Your logic here (e.g., move the camera, take a screenshot)
    // or...
    if (GEngine) {
        GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Yellow, FString::Printf(TEXT("Action Triggered: %s"), *Message));
    }
}
```

enable in remote control panel:
1. Edit > Plugins enable remote control api
2. restart the editor
3. place ARestServiceManager actor in the level
r. click the actor in the world outliner and select copy reference. it could look like: `/Game/Maps/Main.Main:PersistentLevel.RestServiceManager_1`

trigger from python:

```
import requests

url = "http://localhost:30010/remote/object/call"
payload = {
    "objectPath": "/Game/Maps/Main.Main:PersistentLevel.RestServiceManager_1",
    "functionName": "TriggerRemoteAction",
    "parameters": {
        "Payload": "Hello from external Python!"
    },
    "generateTransaction": True
}

response = requests.put(url, json=payload)
print(response.json())
```

for reference: https://www.youtube.com/watch?v=ipd0shu8dCk

## enable Remote Control API

Editor > Edit > Plugins > Search Remote Control > Select Remote Control API > restart
