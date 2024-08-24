## 개요
- 문자열의 양쪽 끝에 있는 공백(또는 지정된 문자) 제거함수

## 매개변수
#### chars(optional): 제가할 문자들을 지정할 수 있는 문자열, 지정하지 않으면 기본적으로 공백 (' ')을 제거함

## 반환값
- str: 양쪽 끝에서 공백이나 지정된 문자가 제거된 새 문자열을 반환. 원래 문자열은 변경되지 않음.(문자열은 불변객체이므로)

## 주의 사항
#### 중간의 공백이나 문자
- 문자열의 양쪽 끝에 있는 공백이나 문자를 제거할 뿐, 중감에 있는 공백이나 문자는 제거안됨.
```python
" He  llo ".strip()  # "He  llo"를 반환
```

#### 문자의 순서
- chars 매개변수에 주어진 문자들은 문자열의 양쪽 끝에서 제거될 수 있지만, 중간에 있는 문자나 순서가 맞지 않는 문자는 제거되지 않음.
ex) "acbHellaoabc".strip("cba")  # "Hellao" 반환

#### 원본 문자열 불변
- strip()함수는 원본 문자열을 수정하지 않고 새로운 문자열을 반환

#### lstrip() 및 rstrip()과의 비교
- lstrip() : 문자열의 왼쪽(앞쪽) 끝에서만 공백 또는 지정된 문자 제거
- rstrip() : 문자열의 오른쪽(뒤쪽) 끝에서만 공백 또는 지정된 문자 제거

## 사용예
```python
# 기본 사용법
text = "  Hello, World!  "
stripped_text = text.strip()
print(stripped_text)  # "Hello, World!"

# 특정 문자 제거
text_with_symbols = "###Hello, World!###"
clean_text = text_with_symbols.strip('#')
print(clean_text)  # "Hello, World!"

# 양쪽 끝의 공백뿐만 아니라 특정 문자도 제거
text_with_spaces_and_symbols = "  ###Hello, World!###  "
clean_text = text_with_spaces_and_symbols.strip(' #')
print(clean_text)  # "Hello, World!"
```