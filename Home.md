# 개요
**UnLua**는 UE에 고도로 최적화된 **Lua 스크립팅 솔루션**입니다. UE 프로그래밍 모델을 따르며, 기능이 풍부하고 배우기 쉬우며, UE 프로그래머가 별다른 학습 비용없이 사용할 수 있습니다.

# UE에서 Lua 사용
* 글루 코드(Glue Code) 없이 모든 UCLASS, UPROPERTY, UFUNCTION, USTRUCT, UENUM에 직접 액세스할 수 있습니다.
* 블루프린트(이벤트/함수)에 정의된 구현을 대체(Override)합니다.
* 다양한 유형의 이벤트 알림(Event Notify)을 처리합니다 ( 리플리케이션 / 애니메이션 / 입력 ).

기능에 대한 자세한 설명은 [기능 목록](Doc/Detail/Features)을 참고하시기 바랍니다.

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
  * 01_HelloWorld(Contents/Script/Tutorial/01_HelloWorld.lua) 빠른 시작 예제
  * 02_OverrideBlueprintEvents(Contents/Script/Tutorial/02_OverrideBlueprintEvents.lua) 오버라이드 블루프린트 이벤트 (오버라이드 함수)
  * 03_BindInputs(Contents/Script/Tutorial/03_BindInputs.lua) 입력 이벤트 바인딩
  * 04_DynamicBinding(Contents/Script/Tutorial/04_DynamicBinding.lua) 동적 바인딩
  * 05_BindDelegates(Contents/Script/Tutorial/05_BindDelegates.lua) 델리게이트 바인딩, 바인딩 해제 및 트리거링
  * 06_NativeContainers(Contents/Script/Tutorial/06_NativeContainers.lua) 엔진 레이어 네이티브 컨테이너 액세스
  * 07_CallLatentFunction(Contents/Script/Tutorial/07_CallLatentFunction.lua) 동시 프로세스 내 `Latent` 함수 호출
  * 08_CppCallLua(Contents/Script/Tutorial/08_CppCallLua.lua) C++에서 Lua 호출하기
  * 09_StaticExport(Contents/Script/Tutorial/09_StaticExport.lua) Lua에서 사용하기 위한 커스텀 타입의 정적 익스포트
  * 10_Replications(Contents/Script/Tutorial/10_Replications.lua) 네트워크 리플리케이션 이벤트 오버라이드
  * 11_ReleaseUMG(Contents/Script/Tutorial/11_ReleaseUMG.lua) UMG 관련 오브젝트 릴리즈
  * 12_CustomLoader(Contents/Script/Tutorial/12_CustomLoader.lua) 커스텀 로더
  * 13_AnimNotify(Contents/Script/Tutorial/AN_FootStep.lua) 애니메이션 알림

# 실전 예제
UnLua 포함된 Lyra(https://github.com/xuyanghuang-tencent/LyraWithUnLua) 초보자를 위한 게임 팩을 기반으로한 완전한 예제입니다.

# 문서
주요 참고 목록 : [설정옵션](https://github.com/reliath/UnLua/wiki/Settings) | 디버깅(Doc/Debugging) | 유용한팁(Doc/Tips) | 콘솔명령어(Doc/ConsoleCommand) | FAQ(Doc/FAQ)

# 자세한 설명

* [프로그래밍 가이드](Doc/Detail/ProgrammingGuide) : UnLua의 주용 기능 및 프로그래밍 모드 소개
* [플러그인 및 모듈](Doc/Detail/Plugins) : 플러그인 디렉터리 아래에 있는 플러그인 및 플러그인에 포함된 모듈 목록
* [기능 목록](Doc/Detail/Features): 더 자세한 기능에 관련된 설명
* [구현 원칙](Doc/Detail/Principles) : UnLua의 두가지 Override 매커니즘 소개
* [API](Doc/Detail/APIs) : UnLua 에 대한 자세한 설명

기술 지원
권장 VSCode 플러그인 : Lua Booster

