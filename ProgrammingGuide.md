# I. 개요
UnLua는 기능이 풍부하고 고도로 최적화된 UE 스크립팅 솔루션입니다. 개발자는 루아를 사용하여 게임 로직을 작성할 수 있으며, 루아의 핫 리로드 기능 덕분에 게임 로직의 반복 작업을 훨씬 빠르게 수행할 수 있습니다. 이 글에서는 언루아의 주요 기능과 기본 프로그래밍 모델을 소개합니다.

---

# 2. 엔진에 Lua 바인딩하기
UnLua는 Lua와 엔진 레이어를 바인딩하는 두 가지 방법, 즉 정적 바인딩과 동적 바인딩을 각각 제공합니다:

## 정적 바인딩

#### C++
UCLASS는 `IUnLuaInterface` 인터페이스를 구현하고 `GetModuleName_Implementation()`에서 Lua 파일 경로를 반환하기만 하면 됩니다.

! [cpp_unlua_interface](... /이미지/cpp_unlua_interface.png)

#### 블루프린트
블루프린트는 `UnLuaInterface` 인터페이스를 구현하고 `GetModuleName()` 에 Lua 파일 경로를 반환하기만 하면 됩니다.

! [BP_UNLUA_인터페이스](... /이미지/bp_unlua_interface.png)
! [bp_getmodulename](. /이미지/bp_getmodulename.png)

## 동적 바인딩

다이내믹 바인딩은 런타임에 스폰된 액터와 오브젝트에 적용됩니다.

#### Actor

```cpp
local Proj = World:SpawnActor(ProjClass, Transform, ESpawnActorCollisionHandlingMethod.AlwaysSpawn, self, self.Instigator, "Weapon.BP_. DefaultProjectile_C")
```

`Weapon.BP_DefaultProjectile_C`는 [Lua 모듈 경로](#Lua 모듈 경로)입니다.

#### Object

```lua
local ProxyObj = NewObject(ObjClass, nil, nil, "Objects.ProxyObject")
```

`Objects.ProxyObject`는 [루아 모듈 경로](#Lua 모듈 경로)입니다.

## Lua 모듈 경로

정적 바인딩과 동적 바인딩 모두 Lua 모듈 경로를 지정해야 합니다. 점(.)으로 구분된 **{프로젝트 디렉토리}/Content/Script** 아래의 Lua 파일에 대한 **상대 경로**입니다.

---

# III. Lua에서 엔진 호출하기

UnLua는 Lua 측에서 엔진에 접근하는 두 가지 방법을 제공합니다:

1. 반사 시스템을 사용하여 동적으로 내보내기
1. 리플렉션 시스템을 우회하여 클래스, 멤버 변수, 멤버 함수, 전역 함수, 열거형 등과 같은 정적으로 익스포트합니다.

## 반사 시스템을 사용한 동적 내보내기

리플렉션 시스템을 사용한 동적 내보내기, 더 깔끔하고 간결한 코드, 많은 글루 코드가 필요 없습니다.

### UCLASS에 액세스하기

```lua
local Widget = UE.UWidgetBlueprintLibrary.Create(self, UE.UClass.Load("/Game/Core/UI/UMG_Main_C"))
```

**UE** 는 그 위에 있는 프로퍼티에 접근할 때 지연 로딩으로 엔진 유형을 가져오는 글로벌 오브젝트입니다.

**UWidgetBlueprintLibrary** 는 UCLASS 입니다. 해당 Lua 클래스 이름 규칙은 다음과 같아야 합니다:

`C++ 접두사` + `클래스 이름` + `_C`입니다.

여기서 접미사 `_C` 는 블루프린트 유형을 나타냅니다 (예: `AActor` (네이티브 클래스), `ABP_PlayerCharacter_C` (블루프린트 클래스)).

### UFUNCTION 액세스

```lua
Widget:AddToViewport(0)
```

`AddToViewport`는 `UUserWidget`의 UFUNCTION이고 `0`은 함수 파라미터입니다.(`BlueprintCallable` 또는 `Exec` 으로 표시된) UFUNCTION의 파라미터에 기본값이 있는 경우, Lua 코드에서 무시할 수 있습니다:

```lua
Widget:AddToViewport()
```

#### 출력 값 처리하기

출력 값에는 **non-constant parameter**와 **return parameter**가 포함되며, 두 파라매터는 **기본타입(Primitive : bool, int, number, string)**과 **비기본타입(Non-primitive : userdata)**을 구분합니다.

출력 값에는 **비상수 파라미터**와 **리턴 파라미터**가 포함되며, 두 파라미터는 Primitive Type(bool, int, number, string)과 **Non-Primitive Type(Custom Data)**을 구분합니다.

##### 상수가 아닌 매개변수
###### Primitive

! [OUT_PRIMITIVE_TYPES](... /이미지/out_primitive_types.png)

루아 코드:

```lua
local Level, Health, Name = self:GetPlayerBaseInfo()
```

###### Non Primitive
! [out_non_primitive_types](. /이미지/아웃_비원시적_유형.png)

Lua에서 이를 호출하는 방법은 두 가지가 있습니다:

```lua
local HitResult = FHitResult()
self:GetHitResult(HitResult)
```

또는

```lua
local HitResult = self:GetHitResult()
```

첫 번째 사용법은 C++와 비슷하며 특히 루프에서 여러 번 호출할 때 두 번째 사용법보다 훨씬 더 성능상으로 효율적입니다.

##### 반환 매개변수
###### Primitive Types
! [ret_primitive_types](. /이미지/return_primitive_types.png)

루아 코드:

```lua
local MeleeDamage = self:GetMeleeDamage()
```

###### Non Primitive Types
! [ret_non_primitive_types](. /이미지/return_non_primitive_types.png)

Lua에서 이를 호출하는 방법은 세 가지가 있습니다:

```lua
local Location = self:GetCurrentLocation()
```

또는

```lua
local Location = UE.FVector()
self:GetCurrentLocation(Location)
```

그리고

```lua
local Location = UE.FVector()
local LocationCopy = self:GetCurrentLocation(Location)
```

첫 번째가 가장 직관적이지만, 루프에서 여러 번 호출하면 후자의 두 가지가 더 높은 퍼포먼스를 냅니다. 세 번째는 다음과 같습니다:

```lua
local Location = UE.FVector()
self:GetCurrentLocation(Location)
local LocationCopy = Location
```

#### Latent Function

잠복 함수(latent function)를 사용하면 개발자가 비동기 로직을 동기 코드 스타일로 작성할 수 있습니다. **지연**은 대표적인 잠복 함수입니다:

! [latent_function](... /이미지/잠복_함수.png)

Lua 코루틴 내에서 Latent 함수를 호출할 수 있습니다:

```lua
coroutine.resume(coroutine.create(function(GameMode, Duration)
    UE.UKismetSystemLibrary.Delay(GameMode, Duration)
end), self, 5.0)
```

### USTRUCT 액세스

```lua
local Position = UE.FVector()
```

**FVector** 는 USTRUCT 입니다.

### UPROPERTY 액세스

```lua
local Position = FVector()
Position.X = 256.0
```

**X** 는 **FVector** 의 UPROPERTY 입니다.

### Delegate

다음 예제에서 첫 번째 파라미터는 델리게이트 바인딩의 수명을 지정하는 `UObject`입니다. 즉, 오브젝트가 무효화되면, 예를 들어 쓰레기가 수집되면 해당 콜백도 무효화됩니다.

따라서 비즈니스 코드에서 객체가 소멸될 때 모든 델리게이트의 바인딩을 수동으로 해제할 필요는 없습니다(바인딩하고 바인딩 해제하는 것이 좋은 코딩 관행이지만).

#### Unicast Delegate
`self.Track`은 `FTimelineFloatTrack`의

```lua
-- 바인딩
self.Track.InterpFunc:Bind(self, self.OnZoomInOutUpdate)

-- 바인딩 해제
self.Track.InterpFunc:Unbind(self, self.OnZoomInOutUpdate)

-- 실행
self.Track.InterpFunc:Execute(0.5)
```

#### Multicast Delegate

`self.Button`은 `UButton`입니다.

```lua
-- 콜백 추가
self.Button.OnClicked:Add(self, self.OnClicked_ExitButton)

-- 콜백 제거
self.Button.OnClicked:Remove(self, self.OnClicked_ExitButton)

-- 모든 콜백 지우기
self.Button.OnClicked:Clear()

-- 트리거된 모든 콜백을 브로드캐스트합니다.
self.Button.OnClicked:Broadcast()
```

#### 할당 및 매개변수 전달

```lua

-- 할당(바인딩과 동일)
self.Track.InterpFunc = { self, self.OnZoomInOutUpdate }

-- 델리게이트 파라미터 전달
UE.UKismetSystemLibrary.K2_SetTimerDelegate({ self, self.OnZoomInOutUpdate }, 1, true)
```

### 열거형 UENUM

```lua
-- C++ 유형
print(UE.EAttachmentRule.SnapToTarget)

-- 블루프린트 유형 (UUserDefinedEnum)
local MyEnum = UE.UObject.Load("/Game/Enums/MyEnum")
print(MyEnum.Value1)

-- 커스텀 콜리전 열거 유형
print(UE.EObjectTypeQuery.Player)
print(UE.ETraceTypeQuery.Weapon)
```

커스텀 콜리전 열거형(./CollisionEnum.md) 를 사용하면 구성된 이름으로 열거형 값에 직접 액세스할 수 있습니다.

---

# 4. 엔진에서 Lua 호출하기

UnLua는 C++/스크립트 경계를 넘나드는 블루프린트 유사 솔루션을 제공하여, C++/블루프린트 코드에서 Lua를 호출할 수 있습니다.

## 블루프린트 이벤트 대체하기

다음을 포함한 **블루프린트 이벤트**의 모든 구현을 Lua 코드 오버라이드로 대체할 수 있습니다:

**'BlueprintImplementableEvent'** 로 표시된 UFUNCTION
**'BlueprintNativeEvent'** 로 표시된 UFUNCTION
* 블루프린트에 정의된 **모든** 이벤트/함수

### 예제 (반환값이 없는 블루프린트 이벤트)

! [bp_imp_event](. /이미지/bp_imp_event.png)

Lua에서 직접 대체할 수 있습니다:
```lua
function BP_PlayerController_C:ReceiveBeginPlay()
    print("Lua로 ReceiveBeginPlay!")
end
```

### 예제 (반환값이 있는 블루프린트 이벤트)

! [bp_imp_event_ret](. /이미지/bp_imp_event_return_values.png)

반환값과 Out 파라미터를 차례로 Lua 에서 반환하거나, Out 파라미터가 반환되지 않는 경우 기본적으로 들어오는 파라미터를 반환할 수 있습니다.

```lua
function BP_PlayerCharacter_C:GetCharacterInfo(HP, Position, Name)
    return true, 99, FVector(128.0, 128.0, 0.0), "Marcus"
end
```

## 애니메이션 이벤트 교체

! [anim_notify](. /이미지/anim_notify.png)

``` lua
function ABP_PlayerCharacter_C:AnimNotify_NotifyPhysics()
    UBPI_Interfaces_C.ChangeToRagdoll(self.Pawn)
end
```

Lua 함수 이름은 **'AnimNotify_'** + **{event name}**이어야 합니다.

## 입력 이벤트 대체

! [action_axis_inputs](. /이미지/액션_축_입력.png)

참조 예: 03_BindInputs(../../Content/Script/Tutorials/03_BindInputs.lua)

## 리플리케이션 이벤트 교체

참조 예제: 10_Replications(../../Content/Script/Tutorials/10_Replications.lua)

## 대체된 함수 호출하기

Lua로 원래 구현을 재정의한 경우 `Overridden`을 통해 원래 함수에 계속 액세스할 수 있습니다.

```lua
function BP_PlayerController_C:ReceiveBeginPlay()
    local Widget = UWidgetBlueprintLibrary.Create(self, UClass.Load("/Game/Core/UI/UMG_Main"))
    위젯:뷰포트에 추가()
    self.Overridden.ReceiveBeginPlay(self)
end
```

`self.Overridden.ReceiveBeginPlay(self)`는 원래 블루프린트에서 구현된 대로 `ReceiveBeginPlay`를 호출합니다.

## C++에서 Lua 함수 호출하기

* 전역 함수

```cpp
template <typename... T>
FLuaRetValues Call(lua_State *L, const char *FuncName, T&&... Args);
```

* 글로벌 테이블의 함수

```cpp
template <typename... T>
FLuaRetValues CallTableFunc(lua_State *L, const char *TableName, const char *FuncName, T&&... Args).
```

---

# V. 가비지 컬렉션

UnLua 버전 2.2부터 Lua 환경에서는 더 이상 `UObject`에 대한 참조를 추가하지 않으므로 더 이상 Lua 측에서 참조되는 객체로 인해 해제할 수 없는 메모리로 인한 메모리 누수를 더이상 걱정할 필요가 없습니다.

UEGC에 의해 회수된 Lua 측의 객체에 접근하면 '해제된 객체의 프로퍼티를 읽으려고 시도했습니다'와 같은 에러가 발생합니다.

이러한 오류가 발생하면 오브젝트가 UE 레퍼런스 체인에 있는지 확인해야 하며 다음과 같은 옵션을 사용할 수 있습니다:

1. 개체를 UPROPERTY 에 할당합니다. UProperty는 C++ 또는 BP의 Property 일수 있습니다.
2. 오브젝트를 AddToRoot 로 루트에 추가합니다.
3. `UnLua.Ref(Object)` 를 사용하여 [레퍼런스 프록시]를 생성합니다(#ReferenceProxy).

## ReferenceProxy

Lua 측에서 `UObject`에 대한 참조를 유지해야 하는데 이를 할당할 적절한 참조 체인이 없는 경우, `UnLua.Ref` 인터페이스를 사용하여 참조 프록시를 사용합니다:

```lua
local MyClass = UE.UClass.Load("/Game/MyClass")

-- RefProxy 오브젝트가 luagc 가 아닌 한, 항상 MyClass 오브젝트에 대한 레퍼런스를 보유합니다.
RefProxy = UnLua.Ref(MyClass)

-- nil을 할당하면, 참조 프록시는 다음 luagc에서 회수되어 UObject에 대한 참조가 제거됩니다.
RefProxy = nil
```

동일한 `UObject`에서 `UnLua.Ref`를 여러 번 호출하면 매번 동일한 레퍼런스 프록시가 반환되므로 중복 레퍼런스에 대해 걱정할 필요가 없습니다.

또는, `UObject`에 대한 참조의 참조 라이프사이클을 루아 측의 참조 프록시 라이프사이클과 동기화할 수도 있습니다.

```lua
-- 예를 들어, UMyWidget 유형이 있습니다 (다른 선언은 생략).
function UMyWidget:Construct()
    self.MyClass = UE.UClass.Load("/Game/MyClass")
    self.ClassRef = UnLua.Ref(self.MyClass)
end

-- 인스턴스를 생성하고 AddToViewport 를 호출합니다.
-- MyWidget이 UE 레퍼런스 체인에 있으므로, 이 UI는 UE에서 회수되지 않습니다.
-- 에 바인딩된 해당 테이블도 회수되지 않으며, 따라서 MyClass 도 회수되지 않습니다.
local MyWidget = NewObject(UMyWidget)
MyWidget:AddToViewport()

-- UE 레퍼런스 체인이 제거되면, MyWidget 은 UEGC 가 됩니다.
-- 가 되므로, 테이블의 루아 쪽은 Lua 에 의해 GC 가 되고 ClassRef 도 GC 가 됩니다.
-- 따라서 레퍼런스 프록시가 UObject 에 대한 Lua 레퍼런스를 UE 측에 동기화시킨다고 이해할 수 있습니다.
MyWidget:RemoveFromViewport()
```

가끔 로직이 레퍼런스를 제거하기 위해 프록시 오브젝트를 비우는 것을 잊어버리거나, 즉시 레퍼런스를 제거할 수 있기를 기대하는 경우(예: "게임에 들어가면 모든 로비 UI 해제" 같은 명확한 타이밍)가 있을 수 있습니다.

`UnLua.Unref(Object)` 를 사용하여 강제로 참조를 해제할 수 있습니다.

참조가 해제되면 UEGC는 오브젝트를 정상적으로 재활용할 수 있습니다. 재활용이 완료되면 모든 Lua 측에서 오브젝트에 다시 접근할 때 오류 메시지가 표시되며 릴리스 로직을 쉽게 패치할 수 있습니다.

# VI. 기타

StaticExport(./StaticExportBinding.md)
CustomGeneratedLuaTemplate(./CustomTemplate.md)
