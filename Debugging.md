# 디버깅
## LuaPanda/LuaHelper로 디버깅하기

### I. 준비 과정
1. VSCode 앱 마켓플레이스에서 [LuaPanda](https://marketplace.visualstudio.com/items?itemName=stuartwang.luapanda) / [LuaHelper](https://marketplace)를 설치합니다. .visualstudio.com/items?itemName=yinfei.luahelper)
2. [LuaPanda 공식 저장소](https://github.com/Tencent/LuaPanda/tree/master/Debugger)에서 `LuaPanda.lua`를 가져와 `{UE project}/Content/Script` 디렉토리에 넣습니다.
3. Lua 코드에 `require("LuaPanda").start("127.0.0.1",8818)`를 추가합니다.

### II. 디버깅 시작
VSCode 환경은 각 플러그인의 설정 문서를 참고하시기 바라며, 여기서는 반복하지 않습니다.
- [LuaPanda](https://github.com/Tencent/LuaPanda)
- [LuaHelper](https://github.com/Tencent/LuaHelper)

참고: 디버거는 '루아소켓'에 의존하고 있으며, UnLua는 확장 플러그인을 통해 통합되었으므로 연결이 되지 않는다면 `{UE project}/Plugins/UnLuaExtensions` 디렉터리가 존재하는지 확인하시기 바랍니다.

## LuaBooster로 디버깅하기

TODO.
