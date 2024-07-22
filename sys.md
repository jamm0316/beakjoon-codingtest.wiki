## 개요
- 표준 라이브러리의 일부, 인터프리터와 관련된 여러가지 변수와 함수를 제공
- 파이썬 인터프리터의 기본적인 시스템 기느을 제어하고 다양한 시스템 관련 작업을 수행하는데 유용

## 주요 구성 요소와 기능
### 1. 표준입출력
#### sys.stdin (standard input)
- stdin: 표준 입력 스트림, standard input 으로 기본적으로 키보드 입력이지만, 리다이렉션이나 파이프를 통한 파일이나 다른 프로그램의 출력을 입력으로 받을 수 있다.
  - 리다이렉션 : 표준 입력, 출력, 오류 스트림을 파일이나 다른 장치로 변경  
    예를 들어 파일로 부터 입력을 읽고 결과를 다른 파일로 출력
  - 파이프 : 한 프로그램의 출력을 다른 프로그램의 입력으로 사용  
- read(), readline(), readlines() 등의 메서드를 사용할 수 있음  

#### sys.stdout (standard output)
- stdout: 표준 출력 스트림, 프로그램이 실행되는 동안 결과를 출력하는데 사용. 기본적으로 콘솔(터미널)에 출력
- write(), writelines() 등의 메서드 사용

#### sys.stderr (standard error)
- stderr: 표준 에러 스트림, 프로그램이 실행되는 동안 오류 메시지 출력하는데 사용. 기본적으로 콘솔(터미널)에 출력
- write(), writelines() 등의 메서드 사용

### 2. 명령줄 인수
#### sys.argv (argument vector)
- argv: 명령줄에서 python 스크립트로 전달된 인수 리스트
- 리스트의 첫 번째 요소('sys.argv[0]')는 스크립트의 이름 포함
```python
python script.py arg1 arg2
['script.py', 'arg1', 'arg2']
```

### 3. 프로그램 종료
#### sys.exit([arg])
- 프로그램을 종료하는 함수
- 선택적 인수 arg는 종료상태를 나타내며, 기본값은 0
  - '0'은 성공적인 종료를, '0'이 아닌 값은 비정상적인 종료를 나타냄

### 4. 인터프리터 정보
#### sys.version
- Python 인터프리터의 버전을 포함하는 문자열
#### sys.version_info
- 버전을 튜플형태로 제공
  - ex) Python 3.8.5 => (3, 8, 5, 'fianl', 0)
#### sys.platform
- 실행 중인 플랫폼의 식별자를 포함하는 문자열
  - ex) 'win32', 'darwin', 'linux'

### 5. 모듈경로
#### sys.path
- 모듈을 찾는 경로의 리스트
- 디렉토리들을 순서대로 검색하여 모듈을 찾음
- 현재 디릭토리와 표준 라이브러리 디렉토리가 포함됨
#### sys.modules
- 현재 로드된 모든 모듈을 나타내는 사전 객체
- 모듈 이름을 키로, 모듈 객체를 값으로 가짐

### 6. 시스템 관련 정보
#### sys.maxsize
- 정수형 최대 크기를 나타내는 정수값
#### sys.getrecursionlimit()
- 인터프리터의 최대 재귀 깊이 반환
#### sys.setrecursionlimit(limit)
- 최대 재귀 깊이 설정