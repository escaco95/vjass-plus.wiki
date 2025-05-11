vJASS+ 위키에 오신 걸 환영합니다

## 주석 작성하기

`vJASS+` 는 `python` 언어 스타일의 주석을 제공합니다.

> 대응되는 vJASS 기능

```java
// 한 줄 주석
/* 여러
줄
주석 */
```

> 사용 사례

```python
# 한 줄 주석
"""
여러
줄
주석
"""
```


## Import 구문

개발하고자 하는 유즈맵의 규모에 따라, 여러분의 코드가 길어질 수 있습니다. <br/>
코드를 여러 파일로 분산한 다음, 분산한 파일의 코드를 포함하고 싶을 때 사용합니다.


또한 `vJASS+` 의 `Import` 구문은 환경변수의 존재 여부에 따라 특정 파일을 불러올지, 불러오지 않을지 결정할 수 있습니다.

> 대응되는 vJASS 기능

```java
//! import "경로"
```

> 사용 사례

```
import 파일경로
import 폴더경로.*
import 폴더경로.**
when 환경변수 import 경로
```

> 상세 설명

- 모든 `vJASS+` 파일은 반드시 `.jp` 확장자로 끝나야 합니다.
- `경로` 에서 파일의 확장자는 생략해야 합니다.
  - 예시) 🚫 `import OtherFile.jp`, 👌 `import OtherFile`
- `환경변수` 는 `vJASS+ py 파일` 을 실행할 때 `명령줄` 뒤에 붙인 추가 옵션입니다
  - 환경변수 없는 예시) `python vjassp.py "MyRPGMap.jp"`
    - 이 경우 `when DEBUG` 이름이 붙은 import 구문은 무시됩니다
  - 환경변수 사용 예시) `python vjassp.py "MyRPGMap.jp" DEBUG REFORGED` 
    - 이 경우 `when DEBUG`, `when REFORGED` 에 해당하는 import 구문이 처리됩니다
- `.*` 폴더 얕은 import
  - 경로를 `.*` 으로 끝낸 경우, 해당 폴더 내의 모든 `.jp` 파일을 import 합니다
- `.**` 폴더 전체 import
  - 경로를 `.**` 으로 끝낸 경우, 해당 폴더와 모든 하위 폴더 내 `.jp` 파일을 import 합니다
  - ⚠️ 너무 거대한 폴더를 import 할 경우, 오랜 시간이 걸리거나 변환에 실패할 수 있습니다
    
## Type 구문

`vJASS+` 의 `type` 구문은 새로운 구조체(struct)를 정의합니다. <br/>
단, 빌드 시간 증가 및 의도치 않은 추가 코드의 생성을 방지하기 위해 구조체 기능은 매우 제한적으로 적용됩니다.

> 대응되는 vJASS 기능

```
struct MyType extends array
endstruct
```

> 사용 사례

```
type indexer extends handle
type GameData extends handle
type tick extends integer
```

- `extends handle` 인 경우, `create` `destroy` 가능한 일반 구조체로 취급합니다
- `extends integer` 인 경우, 추가 코드를 만들지 않는 `extends array` 형 구조체로 취급합니다

## Library, Content(Scope) 구문

내 지도에서 제공할 콘텐츠 관련한 코드를 작성하는 `content` 구문. <br/> 
전반적인 맵 콘텐츠에서 사용할 수 있는 공통 기능을 묶고 싶을 때 사용할 수 있는 `library` 구문입니다.

> 대응되는 vJASS 기능

```
library MyLib initializer onInit requires Core
    private function onInit takes nothing returns nothing
        call SetupCore()
    endfunction
endlibrary

scope GameLogic initializer onInit
    private function onInit takes nothing returns nothing
        call InitGame()
    endfunction
endscope
```

> 사용 사례

```
library MyLib:
    uses Core
    init:
        SetupCore()

content GameLogic:
    init:
        InitGame()
```

> 상세 설명

- library <이름>: 으로 블록을 열고, endlibrary 로 닫습니다.
- 내부 uses 구문은 requires 절에, init: 블록은 initializer onInit 형태의 초기화 함수로 자동 추가됩니다.
- content 뒤에 이름을 주거나 생략하면 UUID 기반 이름을 생성합니다.
- 블록 내 init: 및 함수 정의가 모두 scope <이름> initializer onInit 블록으로 묶입니다.

## Native 구문

`native` 구문을 통해 외부 API(네이티브) 함수를 선언할 수 있습니다.

> 대응되는 vJASS 기능

```
native GetUnitX takes unit whichUnit returns real
```

> 사용 사례

```
native MyNativeFunc(a, b) -> integer
native NoArgNative()
```

> 상세 설명

- 형식: `native <이름>(<파라미터 목록>) -> <반환형>`
- 파라미터가 없으면 `nothing`, 반환형이 없으면 `nothing` 으로 처리합니다.

## Function 정의 구문

DSL 함수 정의는 Python 스타일 `:` 블록이며, vJASS `function` 으로 변환됩니다.

> 대응되는 vJASS 기능

```
private function Sum takes integer a, integer b returns integer
    return a + b
endfunction
```

> 사용 사례

```
api Sum(a, b) -> integer:
    return a + b

global InitGame():
    call Setup()
```

> 상세 설명

- 형식: `[(api|global) ]<이름>(<파라미터>) -> <반환형>:`
- `api` → `public function`, `global` → `private function` 으로 변환됩니다.
- 블록 내 `return`, 함수 호출, 변수 할당은 `call`/`set` 프리픽스가 자동 적용됩니다.

## 변수 선언 구문

DSL 변수 선언은 전역(globals) 및 로컬(local) 변수를 정의합니다.

> 대응되는 vJASS 기능

```
globals
    integer GlobalVar = 5
    real ArrayVar array
endglobals

private function Func() takes nothing returns nothing
    local integer LocalVar
    local constant real ConstLocal = 3.0
endfunction
```

> 사용 사례

```
integer x
real y = 5.0
boolean *flag = true
api string *name = "John"
```

> 상세 설명

- 형식: `[(api|global) ]<타입> [*]<이름> [= 초기값]`
- `*` 를 붙여야 수정 가능한 변수가 됩니다
- `[...]` 배열, `{...}` 해시테이블 초기화가 자동 처리됩니다
- 함수 내부 선언은 `local`, 외부 선언은 자동으로 `globals` 블록으로 호이스팅됩니다.

## 제어문

### If/Elseif/Else 구문

> 대응되는 vJASS 기능

```
if cond then
    // …
elseif cond2 then
    // …
else
    // …
endif
```

> 사용 사례

```
if x > 0:
    Positive()
elseif x < 0:
    Negative()
else:
    Zero()
```

> 상세 설명

- `if <조건>:` → `if <조건> then`
- `elseif <조건>:` → `elseif <조건> then`
- `else:` → `else`
- 자동으로 `endif` 로 블록을 닫습니다

### Loop/While/Until 구문

> 대응되는 vJASS 기능

```
loop
    // 무한 루프
endloop

loop
    exitwhen not(x < 10)
    // while x < 10
endloop

loop
    exitwhen done
    // until done
endloop
```

> 사용 사례

```
loop:
    // 무한 루프

while x < 10:
    // 조건 루프

until done:
    // 조건 만족 시 종료
```

> 상세 설명

- `loop:` → `loop` … `endloop`
- `while <조건>:` → `loop` + `exitwhen not (<조건>)`
- `until <조건>:` → `loop` + `exitwhen <조건>`
- 블록 종료는 자동 `endloop` 처리됩니다. 