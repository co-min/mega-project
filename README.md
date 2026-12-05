# 카페 매장용 출퇴근·급여 관리 서비스

소규모 카페 매장의 직원 정보, 근무 일정, 실제 출퇴근 기록과 급여를 관리하는 Django 웹 서비스입니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 매장·직원 관리 | 매장 정보와 소속 직원 정보를 등록·관리 |
| 근무 일정 관리 | 직원별 근무 일정과 날짜별 근무 예정 정보 관리 |
| 출퇴근 관리 | 출퇴근 시각 기록, 근무기록 수정, 기록별 휴게시간 관리 |
| 근무 현황 확인 | 월별 캘린더에서 근무 예정과 실제 출퇴근 상태 확인 |
| 급여 조회 | 근무기록과 시급 정보를 바탕으로 근무시간, 기본 급여 및 주휴수당 계산 |
| CSV 다운로드 | 월별 급여 내역을 CSV 파일로 다운로드 |

## 주요 구현 내용

### 1. 계산의 기준이 되는 근무기록 관리

근무기록을 수정했을 때 근무시간과 급여를 다시 계산할 수 있도록, 출퇴근 시각과 휴게시간을 계산의 기준 데이터로 관리했습니다. 계산된 값만 다루기보다 어떤 기록에서 나온 결과인지 확인할 수 있도록 구성했습니다.

- 관련 코드: [근무기록 모델](hr_project/attendances/models.py), [급여 계산 로직](hr_project/wages/services.py)

### 2. 근무기록별 휴게시간 반영

직원마다 휴게 여부가 다른 점을 반영해, 휴게시간을 개별 근무기록의 `breaktime` 필드에 분 단위로 저장했습니다. 근무시간 계산 시 해당 기록의 휴게시간을 차감하도록 구현했습니다.

- 관련 코드: [근무기록 모델](hr_project/attendances/models.py), [근무시간 계산](hr_project/attendances/services.py)

### 3. 근무 예정과 실제 기록 분리

예정된 근무와 실제 출퇴근은 서로 다를 수 있으므로, 날짜별 근무 예정은 `DayWorkPlan`, 실제 출퇴근은 `AttendanceRecord`로 분리했습니다. 두 정보를 함께 조회해 근무 예정과 실제 상태를 화면에 표시하도록 구성했습니다.

- 관련 코드: [근무 일정 모델](hr_project/schedules/models.py), [근무 현황 조회 로직](hr_project/attendances/services.py)

### 4. 화면 처리와 계산 로직의 역할 구분

근무시간과 급여 계산 로직을 뷰에서 별도 서비스 함수로 분리했습니다. 뷰에서는 요청 처리와 화면에 전달할 데이터를 구성하고, 서비스 함수에서는 기록 조회와 계산을 담당하도록 역할을 나눴습니다.

- 관련 코드: [급여 뷰](hr_project/wages/views.py), [급여 서비스 함수](hr_project/wages/services.py)

## 기술 구성

| 구분 | 사용 기술 |
| --- | --- |
| 백엔드 | Python, Django |
| 데이터베이스 | PostgreSQL |
| 화면 | Django Templates, HTML, CSS, JavaScript |

## 프로젝트 구조

```text
hr_project/
├── accounts/       # 계정·매장 관리
├── employees/      # 직원 정보 관리
├── schedules/      # 근무 일정 관리
├── attendances/    # 실제 출퇴근 기록·근무 현황
├── wages/          # 급여 계산·조회·CSV 다운로드
├── templates/      # 화면 템플릿
├── static/         # 정적 파일
├── hr_project/     # Django 설정·루트 URL
├── manage.py
└── requirements.txt
```

## 로컬 실행

Python과 PostgreSQL이 필요합니다. Python은 `requirements.txt`에 지정된 Django 버전과 호환되는 버전을 사용합니다.

### 1. 저장소 복제 및 가상환경 생성

```bash
git clone https://github.com/co-min/mega-project.git
cd mega-project
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 2. 의존성 설치

```bash
cd hr_project
pip install -r requirements.txt
```

### 3. 환경변수 설정

PostgreSQL에 사용할 데이터베이스와 사용자를 준비하고, `manage.py`가 있는 `hr_project/` 폴더에 `.env` 파일을 생성합니다. 아래 값은 로컬 환경에 맞게 설정합니다.

```dotenv
SECRET_KEY=replace-with-your-local-secret-key
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=5432
```

Google 로그인, 이메일 인증, 주소 검색 기능을 사용하려면 아래 환경변수에도 해당 서비스의 설정값을 추가해야 합니다.

```dotenv
GOOGLE_CLIENT_ID=
GOOGLE_SECRET=
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
KAKAO_REST_API_KEY=
```

### 4. 마이그레이션 및 서버 실행

```bash
python manage.py migrate
python manage.py runserver
```

브라우저에서 `http://127.0.0.1:8000/`으로 접속합니다.
