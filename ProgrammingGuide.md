[목차]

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

#### 액터
```cpp
local Proj = World:SpawnActor(ProjClass, Transform, ESpawnActorCollisionHandlingMethod.AlwaysSpawn, self, self.Instigator, "Weapon.BP_. DefaultProjectile_C")
```
Weapon.BP_DefaultProjectile_C`는 [Lua 모듈 경로](#Lua 모듈 경로)입니다.

#### 오브젝트
``lua
local ProxyObj = NewObject(ObjClass, nil, nil, "Objects.ProxyObject")
```
오브젝트`` 오브젝트.프록시 오브젝트``는 [루아 모듈 경로](#루아 모듈 경로)입니다.

## Lua 모듈 경로
정적 바인딩과 동적 바인딩 모두 Lua 모듈 경로를 지정해야 합니다. 쉼표로 구분된 **{프로젝트 디렉토리}/콘텐츠/스크립트** 아래의 Lua 파일에 대한 **상대 경로**입니다.

---

# III. Lua에서 엔진 호출하기
UnLua는 Lua 측에서 엔진에 접근하는 두 가지 방법을 제공합니다:
1. 반사 시스템을 사용하여 동적으로 내보내기
2. 리플렉션 시스템을 우회하여 클래스, 멤버 변수, 멤버 함수, 전역 함수, 열거형 등과 같은 정적으로 익스포트합니다.

## 반사 시스템을 사용한 동적 내보내기
리플렉션 시스템을 사용한 동적 내보내기, 더 깔끔하고 간결한 코드, 많은 글루 코드가 필요 없습니다.

### UCLASS에 액세스하기
```lua
local Widget = UE.UWidgetBlueprintLibrary.Create(self, UE.UClass.Load("/Game/Core/UI/UMG_Main_C"))
```

**UE** 는 그 위에 있는 프로퍼티에 접근할 때 지연 로딩으로 엔진 유형을 가져오는 글로벌 오브젝트입니다.

**UWidgetBlueprintLibrary** 는 UCLASS 입니다. 해당 Lua 클래스 이름 규칙은 다음과 같아야 합니다:

'C++ 접두사' + '클래스 이름' + '`_C``입니다.

여기서 접미사 `_C` 는 블루프린트 유형을 나타냅니다 (예: `AActor` (네이티브 클래스), `ABP_PlayerCharacter_C` (블루프린트 클래스)).

### UFUNCTION 액세스
```lua
Widget:AddToViewport(0)
```
'``AddToViewport``는 '``UUserWidget``의 UFUNCTION이고 '``0``은 함수 파라미터입니다.
블루프린트 콜러블` 또는 `Exec` 으로 표시된 UFUNCTION의 파라미터에 기본값이 있는 경우, Lua 코드에서 무시할 수 있습니다: ``
```lua
위젯:애드투뷰포트()
```

#### 출력 값 처리하기
출력 값에는 **비상수 파라미터**와 **리턴 파라미터**가 포함되며, 두 파라미터는 **기본 유형(부울, 정수, 숫자, 문자열)**과 **비기본 유형(사용자 데이터)**을 구분합니다.

##### 비상수 매개변수
###### 기본 유형
! [OUT_PRIMITIVE_TYPES](... /이미지/out_primitive_types.png)

루아 코드:
```lua
지역 레벨, 생명력, 이름 = self:GetPlayerBaseInfo()
```

###### 비 프리미티브 유형
! [out_non_primitive_types](. /이미지/아웃_비원시적_유형.png)

Lua에서 이를 호출하는 방법은 두 가지가 있습니다:

```lua
지역 HitResult = FHitResult()
self:GetHitResult(HitResult)
```
또는
```lua
local HitResult = self:GetHitResult()
```
첫 번째 사용법은 C++와 비슷하며 특히 루프에서 여러 번 호출할 때 두 번째 사용법보다 훨씬 더 성능 효율적입니다.

##### 반환 매개변수
###### 기본 유형
! [ret_primitive_types](. /이미지/return_primitive_types.png)

루아 코드:
```lua
지역 근접 피해 = self:GetMeleeDamage()
```

###### 비 프리미티브 유형
! [ret_non_primitive_types](. /이미지/return_non_primitive_types.png)

Lua에서 이를 호출하는 방법은 세 가지가 있습니다:
```lua
지역 위치 = self:GetCurrentLocation()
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
루아
지역 위치 = UE.FVector()
self:GetCurrentLocation(Location)
local LocationCopy = Location
```

#### 잠복 함수
잠복 함수를 사용하면 개발자가 비동기 로직을 동기 코드 스타일로 작성할 수 있습니다. **지연**은 대표적인 잠복 함수입니다:

! [latent_function](... /이미지/잠복_함수.png)

Lua 연결 내에서 Latent 함수를 호출할 수 있습니다: !