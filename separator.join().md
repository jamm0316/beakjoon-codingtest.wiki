## 개요
- 파이썬의 문자열 메서드.
- 문자열의 시퀸스를 하나의 문자열로 결합하는데 사용.
- 반복 가능한 객체의 모든 요소를 문자열로 변환하고, 각 요소 사이에 호출하는 문자열을 삽입하여 하나의 문자열류 결합

## 기본 형태
```python
separator.join(iterable)
```

## 매개변수
#### separator
- 각 요소 사이에 삽입될 문자열
  - 예를들어, 쉽표(,), 공백( ), 줄바꿈(\n) 등 사용가능
#### interable
- 문자열로 결합할 요소들을 포함하는 반복 가능한 객체.
  - 예를들어, 리스트, 튜플, 문자열 등

## 반환값
- 하나의 문자열 반환 (iterable의 모든 요소를 separator로 결합한 결과)

## 주의사항
#### 1. iterable의 모든 요소는 문자열
- 만약 숫자나 다른 타입의 요소가 포함되어 있으면 TypeError가 발생
```python
items = ['apple', 42, 'banana']
result = ', '.join(items)  # TypeError 발생
```

#### 2. 빈 문자열로 join 호출하기
- iteraable 객체에 아무런 요소도 없으면 빈 문자열 반환
```python
empty_list = []
result = ', '.join(empty_list)
print(result)  # 출력: ""
```

## 사용예
> [!tip]
> ```'\n'.join(['1', '2', '3'])```의 경우  
> 1,2,3 사이에 \n이 삽입됨 => "1\n2\n3"

#### 공백을 사용하여 문자열 결합
```python
words = ['Hello', 'world', 'this', 'is', 'Python']
result = ' '.join(words)
print(result)  # 출력: "Hello world this is Python"
```

#### 쉼표를 사용하여 문자열 결합
```python
items = ['apple', 'banana', 'cherry']
result = ', '.join(items)
print(result)  # 출력: "apple, banana, cherry"
```

#### 줄 바꿈 문자를 사용하여 문자열 결합
```python
lines = ['First line', 'Second line', 'Third line']
result = '\n'.join(lines)
print(result)
#출력:
First line
Second line
Third line
```

#### 빈 문자열을 사용하여 문자열 결합
```python
characters = ['P', 'y', 't', 'h', 'o', 'n']
result = ''.join(characters)
print(result)  # 출력: "Python"
```