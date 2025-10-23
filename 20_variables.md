## 목차
```mermaid
graph LR
    A[Python 변수] --> B[String]
    A --> C[숫자형]
    A --> D[Boolean]
    A --> E[List]
    A --> F[Dictionary]
    
    C --> C1[int]
    C --> C2[float]
    C --> C3[complex]
```

---

## String (문자열)

### 기본 개념
문자열은 텍스트 데이터를 저장하는 불변(immutable) 자료형입니다.

```python
# 문자열 생성 방법
str1 = 'single quotes'
str2 = "double quotes"
str3 = '''multi
line'''
str4 = """triple
quotes"""
```

### 주요 메서드

| 메서드 | 설명 | 예시 |
|--------|------|------|
| `upper()` | 대문자로 변환 | `'hello'.upper()` → `'HELLO'` |
| `lower()` | 소문자로 변환 | `'HELLO'.lower()` → `'hello'` |
| `strip()` | 양쪽 공백 제거 | `'  hi  '.strip()` → `'hi'` |
| `replace()` | 문자열 치환 | `'hello'.replace('l', 'L')` → `'heLLo'` |
| `split()` | 문자열 분할 | `'a,b,c'.split(',')` → `['a', 'b', 'c']` |
| `join()` | 리스트를 문자열로 결합 | `','.join(['a', 'b'])` → `'a,b'` |
| `find()` | 부분 문자열 찾기 | `'hello'.find('ll')` → `2` |
| `startswith()` | 시작 문자열 확인 | `'hello'.startswith('he')` → `True` |

### 문자열 포맷팅

| 방식 | 예시 | 결과 |
|------|------|------|
| f-string (Python 3.6+) | `f"Name: {name}, Age: {age}"` | `Name: Alice, Age: 25` |
| format() | `"Name: {}, Age: {}".format(name, age)` | `Name: Alice, Age: 25` |
| % 연산자 | `"Name: %s, Age: %d" % (name, age)` | `Name: Alice, Age: 25` |

### 문자열 슬라이싱

```mermaid
graph LR
    A["text = Python"] --> B["text[0] → P"]
    A --> C["text[1:4] → yth"]
    A --> D["text[-1] → n"]
    A --> E["text[::2] → Pto"]
```

---

## 숫자형 (Number)

### 숫자 타입 비교

| 타입 | 설명 | 예시 | 사용 사례 |
|------|------|------|-----------|
| `int` | 정수 (무제한 크기) | `42`, `-100`, `0` | 카운팅, 인덱싱 |
| `float` | 부동소수점 | `3.14`, `-0.001`, `2.0` | 과학 계산, 금융 |
| `complex` | 복소수 | `3+4j`, `2j` | 신호 처리, 공학 |

### 산술 연산자

| 연산자 | 의미 | 예시 | 결과 |
|--------|------|------|------|
| `+` | 덧셈 | `10 + 3` | `13` |
| `-` | 뺄셈 | `10 - 3` | `7` |
| `*` | 곱셈 | `10 * 3` | `30` |
| `/` | 나눗셈 (float 반환) | `10 / 3` | `3.3333...` |
| `//` | 몫 (정수 나눗셈) | `10 // 3` | `3` |
| `%` | 나머지 | `10 % 3` | `1` |
| `**` | 거듭제곱 | `10 ** 3` | `1000` |

### 비교 연산자

| 연산자 | 의미 | 예시 | 결과 |
|--------|------|------|------|
| `==` | 같다 | `5 == 5` | `True` |
| `!=` | 다르다 | `5 != 3` | `True` |
| `>` | 크다 | `5 > 3` | `True` |
| `<` | 작다 | `5 < 3` | `False` |
| `>=` | 크거나 같다 | `5 >= 5` | `True` |
| `<=` | 작거나 같다 | `5 <= 3` | `False` |

### 유용한 함수

| 함수 | 설명 | 예시 |
|------|------|------|
| `abs()` | 절댓값 | `abs(-5)` → `5` |
| `round()` | 반올림 | `round(3.14159, 2)` → `3.14` |
| `pow()` | 거듭제곱 | `pow(2, 3)` → `8` |
| `max()` | 최댓값 | `max(1, 5, 3)` → `5` |
| `min()` | 최솟값 | `min(1, 5, 3)` → `1` |

---

## Boolean (불린)

### 기본 개념
참(`True`) 또는 거짓(`False`)을 나타내는 논리 자료형입니다.

```python
is_active = True
is_logged_in = False
```

### Truthy와 Falsy 값

| 범주 | Falsy 값 | Truthy 값 |
|------|----------|-----------|
| 불린 | `False` | `True` |
| 숫자 | `0`, `0.0`, `0j` | 0이 아닌 모든 숫자 |
| 문자열 | `''` (빈 문자열) | 문자가 있는 문자열 |
| 컬렉션 | `[]`, `()`, `{}`, `set()` | 요소가 있는 컬렉션 |
| 특수값 | `None` | 대부분의 객체 |

### 조건 연산자

| 연산자 | 의미 | 설명 예시 |
|--------|------|-----------|
| `and` | 논리곱 (둘 다 True여야 True) | 로그인 상태이면서 관리자일 때만 접근 허용 |
| `or` | 논리합 (하나라도 True면 True) | 관리자이거나 슈퍼유저이면 접근 허용 |
| `not` | 부정 (True → False, False → True) | 로그인하지 않은 경우에만 로그인 버튼 표시 |
| `^` | 배타적 논리합 (둘이 다르면 True) | 둘 중 하나만 활성화되어야 할 경우 사용 |

### 진리표

| A | B | A and B | A or B | not A | not B | A ^ B (XOR) |
|---|---|---------|--------|-------|-------|-------------|
| True | True | True | True | False | False | False |
| True | False | False | True | False | True | True |
| False | True | False | True | True | False | True |
| False | False | False | False | True | True | False |

### 단락 평가 (Short-circuit)

```mermaid
graph TD
    A[A and B] --> B{A가 False?}
    B -->|Yes| C[False 반환<br/>B는 평가 안 함]
    B -->|No| D[B 평가 후 반환]
    
    E[A or B] --> F{A가 True?}
    F -->|Yes| G[True 반환<br/>B는 평가 안 함]
    F -->|No| H[B 평가 후 반환]
```

---

## List (리스트)

### 기본 개념
순서가 있고 변경 가능한(mutable) 컬렉션입니다.

```python
# 리스트 생성
numbers = [1, 2, 3, 4, 5]
mixed = [1, 'hello', 3.14, True]
nested = [[1, 2], [3, 4]]
empty = []
```

### 리스트 연산

| 연산 | 설명 | 예시 |
|------|------|------|
| 인덱싱 | 요소 접근 | `lst[0]`, `lst[-1]` |
| 슬라이싱 | 부분 리스트 | `lst[1:3]`, `lst[::2]` |
| `+` | 연결 | `[1, 2] + [3, 4]` → `[1, 2, 3, 4]` |
| `*` | 반복 | `[1, 2] * 3` → `[1, 2, 1, 2, 1, 2]` |
| `in` | 포함 여부 | `2 in [1, 2, 3]` → `True` |

### 주요 메서드

| 메서드 | 설명 | 예시 | 시간복잡도 |
|--------|------|------|-----------|
| `append(x)` | 끝에 요소 추가 | `lst.append(5)` | O(1) |
| `insert(i, x)` | 특정 위치에 삽입 | `lst.insert(0, 'a')` | O(n) |
| `remove(x)` | 첫 번째 x 제거 | `lst.remove(3)` | O(n) |
| `pop([i])` | i번째 요소 제거 및 반환 | `lst.pop()` | O(1) 끝, O(n) 중간 |
| `clear()` | 모든 요소 제거 | `lst.clear()` | O(1) |
| `sort()` | 정렬 (in-place) | `lst.sort()` | O(n log n) |
| `reverse()` | 역순 정렬 | `lst.reverse()` | O(n) |
| `count(x)` | x의 개수 | `lst.count(2)` | O(n) |
| `index(x)` | x의 첫 인덱스 | `lst.index(3)` | O(n) |
| `extend(iter)` | 리스트 확장 | `lst.extend([4, 5])` | O(k) |

### 리스트 컴프리헨션

```mermaid
graph LR
    A["기본 문법"] --> B["[expression for item in iterable]"]
    C["조건 포함"] --> D["[expression for item in iterable if condition]"]
    E["중첩 반복"] --> F["[expression for i in iter1 for j in iter2]"]
```

```python
# 예시
squares = [x**2 for x in range(5)]  # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

---

## Dictionary (딕셔너리)

### 기본 개념
키(key)와 값(value) 쌍으로 이루어진 변경 가능한(mutable) 컬렉션입니다.

```python
# 딕셔너리 생성
person = {'name': 'Alice', 'age': 25, 'city': 'Seoul'}
empty = {}
dict_constructor = dict(name='Bob', age=30)
```

### 딕셔너리 연산

| 연산 | 설명 | 예시 |
|------|------|------|
| 접근 | 값 가져오기 | `d['key']`, `d.get('key', default)` |
| 추가/수정 | 값 설정 | `d['new_key'] = value` |
| 삭제 | 키-값 쌍 제거 | `del d['key']` |
| `in` | 키 존재 확인 | `'name' in d` → `True` |
| `len()` | 키-값 쌍 개수 | `len(d)` |

### 주요 메서드

| 메서드 | 설명 | 예시 | 반환값 |
|--------|------|------|--------|
| `get(key, default)` | 안전한 값 가져오기 | `d.get('age', 0)` | 값 또는 default |
| `keys()` | 모든 키 | `d.keys()` | dict_keys 객체 |
| `values()` | 모든 값 | `d.values()` | dict_values 객체 |
| `items()` | 모든 키-값 쌍 | `d.items()` | dict_items 객체 |
| `pop(key)` | 키 제거 및 값 반환 | `d.pop('name')` | 제거된 값 |
| `popitem()` | 마지막 키-값 쌍 제거 | `d.popitem()` | (key, value) 튜플 |
| `update(other)` | 딕셔너리 병합 | `d.update({'age': 26})` | None |
| `clear()` | 모든 항목 제거 | `d.clear()` | None |
| `setdefault(key, default)` | 키가 없으면 설정 | `d.setdefault('score', 0)` | 값 |

### 딕셔너리 컴프리헨션

```python
# 기본 형식
{key_expr: value_expr for item in iterable}

# 예시
squares = {x: x**2 for x in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# 조건 포함
even_squares = {x: x**2 for x in range(10) if x % 2 == 0}
# {0: 0, 2: 4, 4: 16, 6: 36, 8: 64}
```

### 중첩 딕셔너리 구조

```mermaid
graph TD
    A[users] --> B["'user1'"]
    A --> C["'user2'"]
    B --> D["{'name': 'Alice'}"]
    B --> E["{'age': 25}"]
    B --> F["{'scores': [90, 85]}"]
    C --> G["{'name': 'Bob'}"]
    C --> H["{'age': 30}"]
    C --> I["{'scores': [88, 92]}"]
```

---

## 자료형 변환

### 변환 함수

| 함수 | 설명 | 예시 |
|------|------|------|
| `str()` | 문자열로 변환 | `str(123)` → `'123'` |
| `int()` | 정수로 변환 | `int('123')` → `123` |
| `float()` | 실수로 변환 | `float('3.14')` → `3.14` |
| `bool()` | 불린으로 변환 | `bool(1)` → `True` |
| `list()` | 리스트로 변환 | `list('abc')` → `['a', 'b', 'c']` |
| `dict()` | 딕셔너리로 변환 | `dict([('a', 1)])` → `{'a': 1}` |
| `tuple()` | 튜플로 변환 | `tuple([1, 2])` → `(1, 2)` |
| `set()` | 집합으로 변환 | `set([1, 2, 2])` → `{1, 2}` |

### 변환 플로우차트

```mermaid
graph LR
    A[String] -->|int/float| B[Number]
    B -->|str| A
    A -->|list| C[List]
    C -->|join| A
    C -->|dict| D[Dictionary]
    D -->|list| C
    E[Any Type] -->|bool| F[Boolean]
```

---

## 자료형 비교표

| 특성 | String | Number | Boolean | List | Dictionary |
|------|--------|--------|---------|------|------------|
| **가변성** | 불변 | 불변 | 불변 | 가변 | 가변 |
| **순서** | 있음 | N/A | N/A | 있음 | 없음 (3.7+부터 삽입 순서 유지) |
| **중복 허용** | 가능 | N/A | N/A | 가능 | 키는 불가, 값은 가능 |
| **인덱싱** | 가능 | N/A | N/A | 가능 | 키로 접근 |
| **주요 사용처** | 텍스트 처리 | 계산 | 조건 분기 | 순서 있는 데이터 | 키-값 매핑 |

---

## 실전 예제

### 1. 문자열 처리
```python
# 이메일 검증
email = "user@example.com"
is_valid = '@' in email and '.' in email.split('@')[1]

# URL 파싱
url = "https://example.com/page?id=123"
protocol = url.split('://')[0]  # 'https'
```

### 2. 숫자 계산
```python
# 평균 계산
scores = [85, 90, 78, 92, 88]
average = sum(scores) / len(scores)

# 할인가 계산
price = 50000
discount_rate = 0.2
final_price = price * (1 - discount_rate)
```

### 3. 조건 처리
```python
# 접근 권한 확인
is_admin = True
is_active = True
can_access = is_admin and is_active

# 로그인 상태 확인
username = input("사용자명: ")
is_logged_in = bool(username)  # 빈 문자열이면 False
```

### 4. 리스트 활용
```python
# 데이터 필터링
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = [n for n in numbers if n % 2 == 0]

# 리스트 정렬
students = [{'name': 'Alice', 'score': 85}, 
            {'name': 'Bob', 'score': 92}]
sorted_students = sorted(students, key=lambda x: x['score'], reverse=True)
```

### 5. 딕셔너리 활용
```python
# 데이터 집계
sales = [
    {'product': 'A', 'amount': 100},
    {'product': 'B', 'amount': 150},
    {'product': 'A', 'amount': 200}
]

total_by_product = {}
for sale in sales:
    product = sale['product']
    total_by_product[product] = total_by_product.get(product, 0) + sale['amount']
# {'A': 300, 'B': 150}
```

---

## 성능 고려사항

### 시간 복잡도 비교

| 연산 | List | Dictionary | 설명 |
|------|------|------------|------|
| 조회 | O(n) | O(1) | dict가 해시테이블 사용으로 빠름 |
| 삽입 (끝) | O(1) | O(1) | 둘 다 효율적 |
| 삽입 (중간) | O(n) | O(1) | list는 요소 이동 필요 |
| 삭제 | O(n) | O(1) | list는 요소 이동 필요 |
| 검색 | O(n) | O(1) | dict의 키 검색이 빠름 |

### 메모리 효율

```mermaid
graph TD
    A[데이터 크기와 타입 선택] --> B{순서 중요?}
    B -->|Yes| C{변경 필요?}
    B -->|No| D{키-값 구조?}
    C -->|Yes| E[List 사용]
    C -->|No| F[Tuple 사용]
    D -->|Yes| G[Dictionary 사용]
    D -->|No| H[Set 사용]
```

---

## 베스트 프랙티스

### 1. 변수 명명 규칙
- **문자열**: `user_name`, `email_address`
- **숫자**: `total_count`, `max_value`
- **불린**: `is_active`, `has_permission`, `can_edit`
- **리스트**: `users`, `items`, `scores` (복수형)
- **딕셔너리**: `user_data`, `config`, `settings`

### 2. 타입 힌팅 (Python 3.5+)
```python
def process_user(name: str, age: int, is_active: bool) -> dict:
    return {'name': name, 'age': age, 'active': is_active}

scores: list[int] = [85, 90, 78]
user_info: dict[str, str] = {'name': 'Alice', 'city': 'Seoul'}
```

### 3. 안전한 코드 작성
```python
# Dictionary - get() 사용
value = data.get('key', default_value)  # KeyError 방지

# List - 인덱스 확인
if 0 <= index < len(lst):
    value = lst[index]

# String - 빈 문자열 확인
if text and text.strip():  # 빈 문자열과 공백 처리
    process(text)
```