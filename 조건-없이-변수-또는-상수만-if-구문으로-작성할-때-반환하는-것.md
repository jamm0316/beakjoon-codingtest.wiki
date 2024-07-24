> [!tip]
> if 구문은 다양한 타입의 값에 따라 다르게 평가한다.(True of False)

## 개요
```python
results = []
if results:
```
위처럼 if 구문에 아무런 조건이 없이 변수 또는 상수만 있다면 if는 어떤 값을 반환할까?  
True? or Flase?  
</br>
  
## 타입에 따른 if구문의 반환 값
### 빈 컨테이너 (리스트, 튜플, 사전, 집합 등) : False
```python
if []:        # 빈 리스트
    print("True")  # 실행되지 않음
if {}:        # 빈 사전
    print("True")  # 실행되지 않음
if set():     # 빈 집합
    print("True")  # 실행되지 않음
if ():        # 빈 튜플
    print("True")  # 실행되지 않음
```

### 비어있지 않은 컨테이너 (리스트, 튜플, 사전, 집합 등) : True
```python
if [1, 2, 3]:  # 비어 있지 않은 리스트
    print("True")  # 실행됨
if {'a': 1}:   # 비어 있지 않은 사전
    print("True")  # 실행됨
if {1, 2, 3}:  # 비어 있지 않은 집합
    print("True")  # 실행됨
if (1, 2, 3):  # 비어 있지 않은 튜플
    print("True")  # 실행됨
```

### 숫자: 0(False), else(True)
```python
if 0:         # 숫자 0
    print("True")  # 실행되지 않음
if 1:         # 숫자 1
    print("True")  # 실행됨
if -1:        # 숫자 -1
    print("True")  # 실행됨
if 3.14:      # 숫자 3.14
    print("True")  # 실행됨
```

### 문자열: empty(False), else(True)
```python
if 0:         # 숫자 0
    print("True")  # 실행되지 않음
if 1:         # 숫자 1
    print("True")  # 실행됨
if -1:        # 숫자 -1
    print("True")  # 실행됨
if 3.14:      # 숫자 3.14
    print("True")  # 실행됨
```

### None: False
```python
if None:
    print("True")  # 실행되지 않음
```