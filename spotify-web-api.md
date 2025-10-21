
<img width="608" height="518" alt="image" src="https://github.com/user-attachments/assets/b71e7909-6781-4769-8e2b-0c1dea85b132" />



# 🛠️ 사용 기술 스택
Backend

Node.js (v22.19.0): 서버 사이드 JavaScript 런타임

Express.js (4.x): 웹 애플리케이션 프레임워크

API & 인증

Spotify Web API: 음악 메타데이터 및 오디오 분석 데이터 제공

OAuth 2.0: Authorization Code Flow를 통한 안전한 사용자 인증

Database

SQLite3: 경량 관계형 데이터베이스

HTTP Client

Axios: Promise 기반 HTTP 클라이언트


***


# 구현 기능


1. 사용자 인증 시스템

동작과정:

* 사용자가 /login 접속

* spotify 로그인 페이지로 이동

* 권한 승인 후 인증 코드 발급

* 인증 코드를 액세스 토큰으로 교환 (1시간 유효)


2. 음악 데이터 수집

구현 기능:

상위 트랙 저장-사용자의 상위 10곡 가져오기,
tracks 테이블에 저장,
user_top_tracks 테이블에 순위 기록

 검색 기반 저장:

곡 이름으로 검색 (최대 5곡),

각 곡마다:

기본 정보 저장,
오디오 특성 API 호출,
태그 자동 생성,
DB 일괄 저장


전체 분석:

상위 10곡의 오디오 특성 일괄 조회

효율적인 API 사용 (배치 요청)


3. 오디오 특성 분석

특성들을 기반으로 자동 태그 생성

추후 추천 알고리즘의 핵심 데이터



4. 태그 자동 생성 알고리즘

구현로직: function generateTags(audioFeatures)

템포, 분위기, 활동 태그 등을 이용

예시:

"APT. - 로제"
→ ["템포: 빠름", "분위기: 신남", "활동: 운동"]



5. 데이터 조회 및 시각화

구현 기능:  app.get('/view-db')



***


# 핵심 성과


기술적 구현

✅ Spotify Web API 통합 완료

✅ OAuth 2.0 인증 시스템 구현

✅ SQLite 데이터베이스 설계 및 구축

✅ 오디오 특성 기반 태그 자동 생성 알고리즘 개발

✅ RESTful API 설계 및 구현
데이터 수집

✅ 사용자별 상위 트랙 수집 기능

✅ 검색 기반 음악 데이터 수집

✅ 오디오 특성 분석 데이터 저장

✅ 자동 태그 생성 및 저장




***


# 진행 예정 (2~4단계)
2단계: 채팅 기능 구현

사용자 입력 분석
자연어 처리를 통한 태그 추출

3단계: 추천 알고리즘

태그 매칭 로직
유사도 계산
개인화 추천

4단계: YouTube 통합

YouTube 검색 API 연동
음악 재생 링크 제공
사용자 인터페이스 개선