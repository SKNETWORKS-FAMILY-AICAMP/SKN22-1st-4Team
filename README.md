# 🍋 레몬 스캐너 (Lemon Scanner)

**자동차 리콜 현황 분석 및 비교 대시보드 (SK Networks Family AI Camp 22기 4조 1차 프로젝트)**

## 1. 🚀 프로젝트 소개

이 프로젝트는 SK Networks Family AI Camp 22기 4조의 1차 프로젝트입니다.

국내에 등록된 차량의 리콜 데이터를 수집, 분석하여 사용자에게 유용한 정보로 제공하는 것을 목표로 합니다. '내 차'의 리콜 이력뿐만 아니라, 구매하고자 하는 중고차의 잠재적 결함을 확인하고, 브랜드별 리콜 통계를 비교 분석할 수 있는 기능을 제공합니다.

### 🍋 'Lemon Scanner' 이름의 유래

이 프로젝트의 이름인 'Lemon Scanner'는 경제학 용어인 **레몬 마켓 (Lemon Market)** 에서 유래했습니다.

'레몬 마켓'은 판매자가 구매자보다 상품(특히 중고차)에 대해 훨씬 더 많은 정보를 가진 **정보의 비대칭성**이 심한 시장을 의미합니다. 이러한 시장에서는 구매자가 좋은 차(복숭아, Peaches)와 나쁜 차(레몬, Lemons)를 구별하기 어려워, 결국 나쁜 **레몬** 차량만 시장에 남게 되는 품질 저하 현상이 발생합니다.

저희 **Lemon Scanner** 프로젝트는 리콜 데이터와 같은 차량의 중요 정보를 투명하게 제공함으로써, 이러한 정보의 비대칭성을 해소하고 사용자가 '레몬'을 **스캔(Scan)**하여 피할 수 있도록 돕는다는 의미를 담고 있습니다.

## 2. 🛠️ 주요 기능

* **메인 대시보드**: 전체 리콜 현황, 최다 리콜 브랜드 등의 통계를 요약하고 최신 리콜 뉴스와 꿀팁을 제공합니다.

* **상세 검색**: 브랜드, 차종, 연도, 핵심 키워드를 조합하여 리콜 내역을 상세하게 검색합니다.

* **차량 비교**: 두 개의 특정 차종을 선택하여 총 리콜 건수, 평균 시정률, 주요 결함 키워드를 시각적으로 비교합니다.

* **브랜드 리포트**: 전체 브랜드의 리콜 건수 순위와 평균 시정률 순위를 확인하여 가장 신뢰할 수 있는 브랜드를 분석합니다.

* **모델 프로필**: 특정 차량 모델의 리콜 사유를 **워드 클라우드(Word Cloud)** 로 시각화하고, 전체 리콜 이력을 제공합니다.

* **회원 기능**: 회원가입 및 로그인을 통해 마이페이지, 관심 차량 등록 등 개인화 기능을 제공합니다. (사이드바에 숨겨져 있음)

## 3. ⚙️ 기술 스택 및 아키텍처

* **Frontend**: `Streamlit`

* **Backend**: `Python`, `Pandas`

* **Database**: `MySQL`

* **APIs**: `Naver Search API` (뉴스 검색용)

* **Visualization**: `Altair`, `Matplotlib`, `WordCloud`

### 데이터베이스 ERD

![데이터베이스 ERD](assets/LemonScanner_diagram.png)

### 프로젝트 구조

```bash
LemonScanner/
│  .gitignore               # Git 버전 관리에서 제외할 파일 목록
│  Home.py                  # Streamlit 앱의 메인(홈) 페이지
│  LICENSE                  # 프로젝트 라이선스 (MIT)
│  README.md                # 프로젝트 설명 (현재 파일)
│  requirements.txt         # Python 의존성 패키지 목록
│
├─.github                   # GitHub 저장소 관련 설정
│  └─ISSUE_TEMPLATE
│          custom.md
│
├─.streamlit                # Streamlit 배포 및 환경 설정
│      secrets.toml         # (★중요) DB 접속 정보, API 키 등 민감 정보
│
├─assets                    # ERD, 스크린샷, 로고 등 정적 파일
│  │  LemonScanner_diagram.png # 1. 프로젝트 ERD
│  │
│  ├─suv_parts             # '부품 사전' 페이지용 이미지
│  │     ... (각종 부품 이미지)
│  │
│  └─화면상세              # 'README.md'용 앱 스크린샷
│        화면페이지1.png
│        ...
│
├─backend                   # 핵심 백엔드 로직 (DB, API)
│     db_manager.py         # 데이터베이스 연결 및 쿼리 실행 관리
│     news_api.py           # Naver Search API 연동
│     search_queries.py     # '상세 검색' 관련 SQL 쿼리
│     stats_queries.py      # '분석 리포트' 통계 관련 SQL 쿼리
│     __init__.py           # Python 패키지 선언 파일
│
├─data                      # 원본 데이터 및 전처리 스크립트
│     4조 프로젝트 자동차 리콜현황 Datebase.xlsx # 가공된 엑셀 데이터
│     python process_data.py  # (데이터 전처리 스크립트로 보입니다)
│     한국교통안전공단_...csv # (원본 공공 데이터)
│
├─pages                     # Streamlit 멀티페이지 (각 서브 메뉴)
│     1_🚀_프로젝트_소개.py
│     2_🍋_상세_검색.py
│     3_📊_분석_리포트.py
│     4_🚗_부품_사전.py
│     5_❓_FAQ & 문의.py
│     6_✍️_회원가입.py       # (★ 사이드바 숨김 처리)
│     7_⚙️_마이페이지.py     # (★ 사이드바 숨김 처리)
│
└─sql                       # 데이터베이스 스키마(DDL) 및 데이터 로더
      4조 프로젝트 ...xlsx  # (DB 적재용 원본 데이터로 보입니다)
      create_db.sql         # 1. 'lemondb' 데이터베이스 생성
      create_tables.sql     # 2. 모든 테이블 스키마 생성
      load_data_from_excel.py # 3. 엑셀 데이터를 MySQL에 적재
```

## 4. 💾 데이터 출처

* 본 프로젝트의 데이터는 공공데이터포털의 [**한국교통안전공단_자동차 리콜대수 및 시정률**](https://www.data.go.kr/data/15125831/fileData.do) 데이터를 기반으로 합니다.

* 4조에서 가공한 **4조 프로젝트 자동차 리콜현황 Datebase.xlsx** 파일을 `sql/load_data_from_excel.py` 스크립트를 통해 MySQL DB에 적재하여 사용하였습니다.

* 최신 뉴스는 **[Naver Search API](https://developers.naver.com/products/service-api/search/search.md)**를 통해 실시간으로 수집됩니다.

## 5. 화면 상세

![화면페이지1](assets/화면상세/화면페이지1.png)
![화면페이지2](assets/화면상세/화면페이지2.png)
![화면페이지3](assets/화면상세/화면페이지3.png)
![화면페이지4](assets/화면상세/화면페이지4.png)
![화면페이지5](assets/화면상세/화면페이지5.png)
![화면페이지6](assets/화면상세/화면페이지6.png)
![화면페이지7](assets/화면상세/화면페이지7.png)

## 6. 👤 팀원 소개

| 이름 | 역할 |
| :--- | :--- |
| **장완식** (팀장) | DB 설계, 백엔드 로직 개발, Streamlit 앱 개발 |
| **문승준** (팀원) | 데이터 가공, 데이터 시각화 |
| **최민호** (팀원) | 데이터 가공, 데이터 시각화 |
| **박준석** (팀원) | 백엔드 로직 개발, Streamlit 앱 개발 |
| **이도훈** (팀원) | 백엔드 로직 개발, Streamlit 앱 개발 |

## 7. LICENSE

This project is licensed under the **MIT License**.
See the `LICENSE` file for details.
