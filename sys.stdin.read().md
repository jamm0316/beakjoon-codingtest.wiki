## 개요
- 표준 입력으로부터 모든 데이터를 한 번에 읽어들임.
- 파일 객체의 'read()'메서드와 동일하게 작동, EOF(입력 스트림 끝)에 도달할 때까지 읽기를 계속함
- 주로 대량의 입력을 한 번에 처리할 때 유용

## 기본형태
EOF(End Of Final) : 어떤 스트림의 끝을 나타내는 조건(파일 끝, 입력 스트림의 끝)
```python
import sys
data = sys.stdin.read([size])
```

## 매개변수
#### [size] (optional)
- 읽어올 최대 바이트 수를 나타내는 정수, 지정하지 않으면 입력 스트림의 끝까지 데이터를 읽어들임.

## 주의사항
#### EOF 처리
- sys.stdin.read()는 EOF에 도달할 때 까지 읽기를 계속하므로, 적절히 EOF가 발생하도록 입력을 제공
#### 블로킹
- 데이터가 없으면 입력이 제공될 때까지 대기하므로, 입력이 없는 경우 프로그램이 무한히 대기할 수 있음.
#### 대용량 입력
- 대량의 데이터를 한 번에 읽어야 할 때 유용하지만, 메모리 사용에 주의해야함.
- 너무 큰 데이터를 한 번에 읽으면 메모리 부족 문제를 일으킬 수 있음.

## 사용예
#### 1. 전체 입력 읽기
```python
import sys

def main():
    # 표준 입력으로부터 모든 데이터를 읽어옴
    data = sys.stdin.read()
    print("입력받은 데이터:")
    print(data)

if __name__ == "__main__":
    main()
```

#### 2. 파일로부터 입력 읽기
```python
import sys

def main():
    # 표준 입력으로부터 모든 데이터를 읽어옴
    data = sys.stdin.read()
    print("파일의 내용:")
    print(data)

if __name__ == "__main__":
    main()
```

#### 3. 제한된 크기의 입력 읽기
```python
import sys

def main():
    # 표준 입력으로부터 최대 100바이트의 데이터를 읽어옴
    data = sys.stdin.read(100)
    print("읽어온 데이터:")
    print(data)

if __name__ == "__main__":
    main()
```