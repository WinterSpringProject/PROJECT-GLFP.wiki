# 🌈 GLFP Code Convention

GLFP Project는 팀 내 원활한 소통과 작업 효율을 증가시키기 위한 목적으로 다음과 같은 Code Convention을 정하였습니다.

# Naming
1. 누구나 알 수 있는 쉽고 직관적인 단어를 사용한다. 
2. 변수는 CamelCase를 기본으로 한다.
3. URL, 파일명은 kebab-case를 기본으로 한다.
4. 패키지명은 반드시 소문자로 작성한다.
5. 함수명은 동사(CamelCase), 클래스명은 명사(UpperCamelCase)

# Structure
1. 패키지는 목적별로 묶는다.
2. Controller 내 로직 구현을 지양한다.(어떤 Service를 호출, Exception 처리 중심)
3. 하나의 메소드와 클래스는 하나의 목적을 가져야 한다.
4. 클래스를 기능별로 세분화하여 최대한 작게 만든다.(클래스 나누는 것을 두려워하지 말 것!)

# Programming
1. 반복되는 코드를 작성하지 않는다.
2. 가독성이 좋은 코드를 작성하자.
3. 모든 예외를 무시하지말고 처리하되, 최대한 세부적인 Exception을 던져야 하고 처리하지 않을 것이라면 그에 대한 주석을 남겨야 한다.




