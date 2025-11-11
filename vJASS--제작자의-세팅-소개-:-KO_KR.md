## 머리말

[이전 게시글](https://github.com/escaco95/vjass-plus/wiki/%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%84%B8%ED%8C%85-:-KO_KR)에서는 vJASS+ 언어를 사용해 볼 수 있는 가장 간단한 방법을 안내했습니다.

이번 게시글은 스크립트 개발 환경 초기 세팅에 대한 Best Practice 를 소개합니다.

1. 새 프로젝트를 시작할 때
2. 추천하는 `main.jp` 와 폴더 구조
3. 끝 그리고 QnA

<br><br><br>

## 새 프로젝트를 시작할 때

1. 환경 세팅하기 (이전 게시글 참고)
  - 빈 폴더 만들기
  - 파이썬 다운받기
  - vJASS+ 빌더 다운받기
2. 파일 세팅하기
  - 스크립트 폴더 만들기 (추천이름:src, scripts 등)
  - 스크립트 폴더 안에 main.jp 파일 만들기
  - 끝!

| 세팅 |
| -- |
| <img width="220" height="311" alt="image" src="https://github.com/user-attachments/assets/414a1aed-f46e-49ac-8b7f-e2dff524b5a5" /> |

<br><br><br>

## 추천하는 `main.jp` 와 폴더 구조

vJASS+ 는 `library` 들의 require 관계를 계층화하여

어떤 장르나 맵에서도 사용할 수 있는 **범용 라이브러리**와

이 게임에서만 유효한 **게임 시스템 라이브러리**등을 구분했습니다.

| scripts 내부의 폴더 구조 |
| -- |
| <img width="220" height="503" alt="image" src="https://github.com/user-attachments/assets/bc1984ec-6a4c-4531-a2f5-5dc2b593ea36" /> |

| `main.jp` 내용 |
| -- |
| <img width="775" height="327" alt="image" src="https://github.com/user-attachments/assets/03d6174c-31c1-4926-b6d5-cb35fb277d71" /> |

<br><br><br>

## 끝

위와 같이 세팅이 끝났다면,

이제 스크립트를 쓰는 일만 남았습니다.

<br><br><br>

### Q : 이 다섯 개의 폴더에는 각각 어떤 걸 써넣어야 하나요???

<br>

> 1-lib 폴더

이 폴더 안에는 지도와 장르에 관계없이 범용으로 사용 가능한 라이브러리만 넣습니다.

```
Tick, GroupUtils, 대기시스템, AngleDistancePolar, Euclid 등...
```

<br>

> 2-data 폴더

이 폴더 안에는 게임에 쓰일 '순수 데이터' 만 다루는 스크립트를 넣습니다.

순수 데이터(hashtable, array, 변수) 말고 **기능(function)** 이 들어가기 시작하면

데이터 관리가 어려워집니다.

```
조합식, 아이템 스탯 정보, 웨이브 정보 등
```

<br>

> 3-system 폴더

이 폴더 안에는 **게임 시스템**을 다루는 스크립트를 넣습니다.

게임 시스템이란??

- 게임 전반에 걸쳐 공통으로 사용되는 코드의 모음입니다
  - 예시) 처치된 유닛이 보스몹이라면...
    - unit 이 boss 인지 구분하는 조건은 게임 내 다양한 곳에서 활용될 수 있음
    - 이렇게 반복적으로 중복으로 등장하는 코드는 게임 시스템으로 묶어 관리하는 방향이 편리함
  - 예시) `integer 현재_라운드 = 0`
    - 현재 라운드라는 값은 보통 게임 내 다양한 곳에서 사용됨
    - 이렇게 여러 곳에서 사용되어야 하는 변수는 게임 시스템으로 묶어 관리하는 방향이 편리함

<br>

> 4-content 폴더

이 폴더 안에는 **게임과 플레이어의 상호작용**을 다루는 스크립트를 넣습니다.

말을 거창하게 했지만, `일반 트리거` 그리고 `vJass scope` 에 해당합니다.

content 내부의 코드는 워크래프트 트리거처럼 설명될 수 있어야 합니다.

```
이벤트 - 어떤 이벤트가 발생하면
액션 - 어떤 동작들이 실행된다
```

**게임과 플레이어의 상호작용** 그 자체죠.

| 콘텐츠 샘플 |
| -- |
| <img width="692" height="967" alt="image" src="https://github.com/user-attachments/assets/2eb5d52d-5499-496a-87b4-857d4efd8b28" /> |

