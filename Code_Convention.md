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
