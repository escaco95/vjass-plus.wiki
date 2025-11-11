vJASS+ 위키에 오신 걸 환영합니다

이 페이지에서는 vJASS+ 작업 환경을 세팅하는 가장 간단한 방법을 소개합니다.

---

## 작업 환경 세팅하기

1. 파이썬 다운로드 받기
2. vJASS+ 빌더 다운로드 받기
3. 끝!

<br>
<br>
<br>

### 1. 파이썬 다운로드 받기

다음 사이트 방문 https://www.python.org/downloads/

<br>

***또는*** 아래 링크로 다운로드 (Windows 7 이하는 이용 불가)
- (64비트) https://www.python.org/ftp/python/3.12.7/python-3.12.7-embed-amd64.zip
- (32비트) https://www.python.org/ftp/python/3.12.7/python-3.12.7-embed-win32.zip
- (ARM) https://www.python.org/ftp/python/3.13.0/python-3.13.0-embed-arm64.zip

<br>

| 다운받은 직후 상태 |
| -- |
| <img alt="image" src="https://github.com/user-attachments/assets/27bb1642-b84e-475d-a29c-25d0baed8ec3" /> |

<br>

| 압축을 풀고 원래 있던 zip 파일은 지운 상태 |
| -- |
| <img alt="image" src="https://github.com/user-attachments/assets/b9e71f85-8a3a-46e8-b187-74f60d0a5b57" /> |

<br>
<br>
<br>

### 2. vJASS+ 빌더 다운로드 받기

최신 vJASS+ 버전 또는 원하는 vJASS+ 버전 찾기

모든 공식 vJASS+ 버전 목록 https://github.com/escaco95/vjass-plus/releases

<br>

| 해당 버전에서 zip 파일 다운로드 |
| -- |
| <img alt="image" src="https://github.com/user-attachments/assets/5e458e09-9892-4e3d-a8c9-5fbcfc444a41" /> |

<br>

| 다운 받은 zip 파일 압축을 해제하고 원래 zip 파일은 삭제 |
| -- |
| <img alt="image" src="https://github.com/user-attachments/assets/385d1859-231c-4711-8882-c53a54e7fc7b" /> |
| <img alt="image" src="https://github.com/user-attachments/assets/87baaa97-1fb3-4836-8779-7d5d9e81b652" /> |

<br>
<br>
<br>

### 3. 끝!

**아무 .jp 파일 만들기**

<img alt="image" src="https://github.com/user-attachments/assets/9d1050b5-40b3-4a65-a103-c2cdb77384f5" />

**.jp 파일을 .bat 파일에 드래그 앤 드롭하기**

또는

**다음과 같이 vscode PowerShell 터미널에서 명령 수행하기**

```
PS ...> ."vjassp.bat" "main.jp"
PS ...> ."d:\디렉토리\경로\vjassp.bat" "d:\디렉토리\경로\main.jp" 
```

**만약 .jp 파일의 이름이 main.jp 일 경우, .bat 파일을 그냥 실행만 하면 자동으로 찾습니다**
