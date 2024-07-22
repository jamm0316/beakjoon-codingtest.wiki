## 개요
- 일정한 간격의 숫자 시퀸스를 생성하는데 사용.
- 반복문과 함께 사용되어 지정된 범위 내에서 루프를 실행

## 기본 형태
```python
range(stop)
range(start, stop)
range(start, stop, step)
```

## 매개변수
#### start(optional)
- 시퀸스의 시작 값을 지정, 기본값은 0
#### stop(essential)
- 시퀸스의 끝 값 지정
- 이 값은 시퀸스에 포함되지 않음
#### step(optional)
- 두 숫자 사이의 간격 지정
- 기본 값은 1

## 반환값
- range() 함수는 객체를 반환
- range 객체는 지정된 범위 내의 숫자를 생성,
- 리스트 처럼 메모리에 모든 숫자를 저장하지 않음, 대신 필요할 때마다 숫자를 생성하는 반복가능한 객체

## 주의사항
#### 1. 메모리의 효율성
- 실제 리스트를 생성하지 않고, 필요할 때마다 값을 생성하는 이터레이터를 반환
- 따라서 메모리 효율성이 높지만, 리스트처럼 사용하려면 list(range())로 변환해야함
```python
r = range(1000)
print(r)  # range(0, 1000)
print(list(r))  # [0, 1, 2, ..., 999]
```

#### 2. 범위 설정
- stop 매개변수는 포함되지 않으므로 원하는 범위보다 하나 더 큰 숫자 지정
```python
for i in range(5):
    print(i)
# 출력: 0, 1, 2, 3, 4 (5는 포함되지 않음)
```

#### 3. 음수 steop 값
- step값을 음수로 설정하면 start 값이 stop 값보다 커야하며, 그렇지 않으면 빈 시퀸스 반환
```python
for i in range(10, 0, -2):
    print(i)
# 출력: 10, 8, 6, 4, 2
```

#### 4. 정수형만 사용 가능
```python
for i in range(1.0, 5.0):  # 오류 발생
    print(i)
```

#### 5. 메모리 사용량
- range()는 메모리를 효율적으로 사용하지만, list(range())와 같이 전체리스트를 생성하는 경우 메모리 사용량이 커질 수 있음. 특히, 큰 범위 숫자를 다룰 때 주의.
```python
r = range(10**6)
print(sum(r))  # 효율적
large_list = list(r)
print(sum(large_list))  # 메모리 사용량 증가
```

#### 6. 범위 내 반복 횟수
- range()에서 start, stop, step을 잘못 설정하면 빈 시퀸스가 반환될 수 있음.
- 이는 반복문이 실행되지 않음을 의미하므로, 올바른 범위 설정
```python
for i in range(10, 0, 1):  # 빈 시퀀스, 반복문 실행 안 됨
    print(i)
```