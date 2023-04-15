! [로고](. /Docs/Images/UnLua.png)

[! [라이선스](https://img.shields.io/badge/license-MIT-blue)](https://github.com/Tencent/UnLua/blob/master/LICENSE.TXT)
[! [release](https://img.shields.io/github/v/release/Tencent/UnLua)](https://github.com/Tencent/UnLua/releases)
[! [PR 환영](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Tencent/UnLua/pulls)

# 개요
**UnLua**는 UE에 고도로 최적화된 **Lua 스크립팅 솔루션**입니다. UE 프로그래밍 모델을 따르며, 기능이 풍부하고 배우기 쉬우며, UE 프로그래머가 학습 비용 없이 사용할 수 있습니다.

# UE에서 Lua 사용
* 글루 코드 없이 모든 UCLASS, UPROPERTY, UFUNCTION, USTRUCT, UENUM에 직접 액세스할 수 있습니다.
* 블루프린트(이벤트/함수)에 정의된 구현을 대체합니다.
* 다양한 유형의 이벤트 알림을 처리합니다 ( 리플리케이션 / 애니메이션 / 입력 ).

기능에 대한 자세한 설명은 [기능 목록](Docs/CN/Features.md)을 참고하시기 바랍니다.

# 최적화된 기능
* 영구 매개변수 캐싱, 최적화된 매개변수 전달, 최적화된 비상수 참조 및 반환값 처리를 포함한 UFUNCTION 호출.
* 엔진과 일관된 메모리 레이아웃으로 컨테이너 클래스(TArray, TSet, TMap)에 액세스하고 Lua Table과 컨테이너 간 변환이 필요 없음.
* 효율적인 구조체 생성, 액세스, GC.
* 커스텀 정적 익스포트 클래스, 멤버 변수, 멤버 함수, 전역 함수, 열거형 지원.

* 플랫폼 지원
* 실행 플랫폼: Windows / Android / iOS / Linux / OSX
* 엔진 버전: 언리얼 엔진 4.17.x - 언리얼 엔진 5.x

**참고**: 4.17.x 및 4.18.x 버전은 Build.cs를 일부 수정해야 합니다.

# 빠른 시작
## 설치
  1. `Plugins` 디렉터리를 UE 프로젝트의 루트에 복사합니다.
  2. UE 프로젝트를 재시작합니다.

## UnLua 여정 시작
**참고**: UE를 처음 사용하는 경우, 더 자세한 [그래픽 버전 튜토리얼](Docs/CN/Quickstart_For_UE_Newbie.md)을 사용하여 다음 단계를 계속 진행하는 것을 권장합니다.
  1. 새 블루프린트를 생성하여 연 다음 UnLua 툴바에서 '바인딩'을 선택합니다(`Alt` 키를 동시에 누르고 있으면 2단계에서 경로를 자동으로 생성할 수 있습니다).
  2. 인터페이스의 `GetModule` 함수에 Lua 파일 경로를 입력합니다(예: `GameModes.BP_MyGameMode`).
  3. UnLua 툴바에서 `Lua 템플릿 파일 생성`을 선택합니다.
  4. `Content/Script/GameModes/BP_MyGameMode.lua`를 열고 코드를 작성합니다.

# 더 많은 예제
  * [01_HelloWorld](콘텐츠/스크립트/튜토리얼/01_HelloWorld.lua) 빠른 시작 예제
  * [02_OverrideBlueprintEvents](콘텐츠/스크립트/튜토리얼/02_OverrideBlueprintEvents.lua) 오버라이드 블루프린트 이벤트 (오버라이드 함수)
  * [03_BindInputs](콘텐츠/스크립트/튜토리얼/03_BindInputs.lua) 입력 이벤트 바인딩
  * [04_DynamicBinding](콘텐츠/스크립트/튜토리얼/04_DynamicBinding.lua) 동적 바인딩
  * [05_BindDelegates](콘텐츠/스크립트/튜토리얼/05_BindDelegates.lua) 델리게이트 바인딩, 바인딩 해제 및 트리거링
  * [06_NativeContainers](콘텐츠/스크립트/튜토리얼/06_NativeContainers.lua) 엔진 레이어 네이티브 컨테이너 액세스
  * [07_CallLatentFunction](콘텐츠/스크립트/튜토리얼/07_CallLatentFunction.lua) 동시 프로세스 내 `Latent` 함수 호출
  * [08_CppCallLua](콘텐츠/스크립트/튜토리얼/08_CppCallLua.lua) C++에서 Lua 호출하기
  * [09_StaticExport](콘텐츠/스크립트/튜토리얼/09_StaticExport.lua) Lua에서 사용하기 위한 커스텀 타입의 정적 익스포트
  * [10_Replications](콘텐츠/스크립트/튜토리얼/10_Replications.lua) 네트워크 리플리케이션 이벤트 오버라이드
  * [11_ReleaseUMG](콘텐츠/스크립트/튜토리얼/11_ReleaseUMG.lua) UMG 관련 오브젝트 릴리즈
  * [12_CustomLoader](콘텐츠/스크립트/튜토리얼/12_CustomLoader.lua) 커스텀 로더
  * [13_AnimNotify](콘텐츠/스크립트/튜토리얼/AN_FootStep.lua) 애니메이션 알림

Translated with www.DeepL.com/Translator (free version)
