## 개요
- 주어진 함수와 반복 가능한(iterable) 객체(리스트, 튜플 등)을 인수로 받아, 각 요소에 대해 지정된 함수를 적용한 결과를 반환

## 기본형태
```python
map(function, iterable, ...)
```

## 매개변수
#### - function: 각 요소에 적용할 함수, 이 함수는 반복가능한 객체의 각 요소에 대해 호출
#### - iterable: 반복 가능한 객체(리스트, 튜플). 이 객체의 각요소에 대해 함수가 적용
#### - ...: 추가적인 반복 가능한 객체들. function이 여러 인수를 취할 수 있는 경우, 여러 반복 가능한 객체들 전달 가능

## 반환값
- map() 함수는 맵 객체를 반환

## 사용예
#### 1. 단일 반복 가능한 객체
```python
# 함수 정의
def square(x):
    return x * x

# 리스트에 함수 적용
numbers = [1, 2, 3, 4, 5]
squared_numbers = map(square, numbers)

# 결과 출력
print(list(squared_numbers))  # [1, 4, 9, 16, 25]
```

#### 2. 익명 함수(lambda)를 사용하는 예제
```python
numbers = [1, 2, 3, 4, 5]
squared_numbers = map(lambda x: x * x, numbers)
print(list(squared_numbers))  # [1, 4, 9, 16, 25]
```

#### 3. 여러 반복 가능한 객체
```python
# 두 리스트의 요소 합
numbers1 = [1, 2, 3]
numbers2 = [4, 5, 6]
sum_numbers = map(lambda x, y: x + y, numbers1, numbers2)
print(list(sum_numbers))  # [5, 7, 9]
```

#### 4. 문자열 변환 예제
```python
# 리스트의 문자열을 정수로 변환
strings = ['1', '2', '3', '4', '5']
integers = map(int, strings)
print(list(integers))  # [1, 2, 3, 4, 5]
```