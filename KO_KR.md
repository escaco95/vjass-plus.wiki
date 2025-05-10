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
import 경로
when 환경변수 import 경로
```

> 상세 설명

- 모든 `vJASS+` 파일은 반드시 `.jp` 확장자로 끝나야 합니다.
- `경로` 에서 파일의 확장자는 생략할 수 있습니다.
  - 예시) 🆗 `import OtherFile.jp`, 🆗 `import OtherFile`
- `환경변수` 는 `vJASS+ py 파일` 을 실행할 때 `명령줄` 에서 뒤에 붙인 태그입니다
  - 환경변수 없는 예시) `python vjassp.py "MyRPGMap.jp"`
    - 이 경우 `when DEBUG` 이름이 붙은 import 구문은 무시됩니다
  - 환경변수 사용 예시) `python vjassp.py "MyRPGMap.jp" DEBUG REFORGED` 
    - 이 경우 `when DEBUG`, `when REFORGED` 에 해당하는 import 구문이 처리됩니다 

