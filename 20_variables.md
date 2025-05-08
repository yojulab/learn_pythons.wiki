## boolean
###  conditional statements

연산자 | 의미 | 설명 예시
-- | -- | --
and | 논리곱 (둘 다 True여야 True) | 로그인 상태이면서 관리자일 때만 접근 허용
or | 논리합 (하나라도 True면 True) | 관리자이거나 슈퍼유저이면 접근 허용
not | 부정 (True → False, False → True) | 로그인하지 않은 경우에만 로그인 버튼 표시
^ | 배타적 논리합 (둘이 다르면 True) | 둘 중 하나만 활성화되어야 할 경우 사용


A | B | A and B | A or B | not A | not B | A ^ B (XOR)
-- | -- | -- | -- | -- | -- | --
True | True | True | True | False | False | False
True | False | False | True | False | True | True
False | True | False | True | True | False | True
False | False | False | False | True | True | False


