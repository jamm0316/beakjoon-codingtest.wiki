## 개요
- 파이썬 내장 함수
- 객체의 길이(항목의 개수) 반환
- 문자열, 리스트, 튜플, 사전(dictionary), 집합 등 다양한 시퀸스 타입 및 컬렉션 타입의 객체에 대해 사용 가능

## 기본형태
```python
len(s)
```

## 반환값
- 객체의 길이를 나타내는 정수 반환
- 객체 유형에 따라 항목의 개수, 문자 수, key의 수를 반환

## 주의사항
#### 1. 비어있는 객체
- 빈 객체에 대해 len()을 호출하면 0이 반환
```python
empty_list = []
print(len(empty_list))  # 출력: 0
```

#### 2. 지원되지 않는 타입
- 길이를 지원하는 객체에서만 사용 가능
- 정수나 부동 소수점 숫자에 대해 len()을 호출하면 TypeError발생
```python
number = 12345
print(len(number))  # TypeError 발생
```

#### 3. 중첩된 구조
- 중첩된 리스트나 사전 등에서는 최상위 레벨의 항목 개수만 반환
```python
nested_list = [[1, 2], [3, 4], [5, 6]]
print(len(nested_list))  # 출력: 3
```

## 사용예
#### 1. 문자의 길이
```python
text = "Hello, world!"
print(len(text))  # 출력: 13
```

#### 2. 리스트의 길이
```python
numbers = [1, 2, 3, 4, 5]
print(len(numbers))  # 출력: 5
```

#### 3. 튜플의 길이
```python
coords = (10, 20, 30)
print(len(coords))  # 출력: 3
```

#### 4. 사전의 길이
```python
student_ages = {'Alice': 20, 'Bob': 22, 'Charlie': 23}
print(len(student_ages))  # 출력: 3
```

#### 5. 집합의 길이
```python
unique_numbers = {1, 2, 3, 4, 5}
print(len(unique_numbers))  # 출력: 5
```