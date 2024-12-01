### Visual Studio Code(VS Code)로 Django 개발 및 디버깅 설정하기

VS Code는 가볍고 강력한 코드 편집기로, Django 개발과 디버깅에 적합한 환경을 제공합니다. 아래는 VS Code를 사용해 Django 프로젝트를 설정하고 디버깅하는 방법입니다.

---

### 1. **필수 확장 프로그램 설치**
1. VS Code에서 **Extensions (확장)** 아이콘 클릭.
2. 아래 확장 프로그램을 설치:
   - **Python**: Python 지원을 위한 필수 확장.
   - **Django**: Django 전용 스니펫과 지원 제공.
   - **Debugger for Python**: Python 디버깅 기능 추가.

---

### 2. **Django 개발 환경 설정**
#### (1) **Python 인터프리터 선택**
1. `Ctrl+Shift+P`를 눌러 **Command Palette**를 열기.
2. **Python: Select Interpreter** 입력.
3. 가상 환경(예: `myenv`)의 `Scripts\python.exe` 선택.

#### (2) **프로젝트 디렉터리 열기**
1. Django 프로젝트의 루트 폴더를 VS Code에서 열기.
2. **파일 > 폴더 열기**를 선택한 후, Django 프로젝트 경로를 지정.

#### (3) **Django 관련 설정**
- VS Code에서 터미널 열기 (`Ctrl+```) 후, 다음 명령을 실행:
  ```bash
  pip install django
  ```

VS Code에서 Django 프로젝트 디렉터리를 여는 두 번째 단계(2번)를 더 자세히 설명하겠습니다.

---

#### **2번 단계: 프로젝트 디렉터리 열기**

##### **예제 시나리오**
1. **프로젝트 생성**  
   이미 Django 프로젝트를 생성했다고 가정하겠습니다.  
   예: 프로젝트 이름이 `myproject`이고, 디렉터리 구조는 다음과 같습니다:
   ```
   myproject/
   ├── manage.py
   ├── myapp/
   │   ├── admin.py
   │   ├── apps.py
   │   ├── models.py
   │   ├── views.py
   │   └── ...
   ├── myproject/
   │   ├── __init__.py
   │   ├── settings.py
   │   ├── urls.py
   │   └── wsgi.py
   └── ...
   ```

##### **단계별 실행**
1. **VS Code 실행**
   - VS Code를 열고 **파일 > 폴더 열기**를 클릭합니다.

2. **프로젝트 폴더 선택**
   - `myproject` 폴더를 선택합니다.
   - 프로젝트 디렉터리 구조가 VS Code의 **Explorer**에 표시됩니다.

3. **가상 환경 활성화**
   - **터미널**을 열기 위해 `Ctrl+\``를 누릅니다.
   - 가상 환경을 활성화합니다:
     ```bash
     # Windows
     myproject\Scripts\activate
     ```

4. **Django 실행 확인**
   - 터미널에서 서버를 실행하여 프로젝트가 제대로 설정되었는지 확인합니다:
     ```bash
     python manage.py runserver
     ```

##### **결과 확인**
- 서버 실행 후 브라우저에서 `http://127.0.0.1:8000/`로 이동합니다.
- Django의 기본 환영 페이지가 나타나면 프로젝트 디렉터리가 올바르게 설정된 것입니다.

---

##### **추가 팁**
- **다양한 디렉터리 구조 구성 예제**  
  큰 프로젝트의 경우 아래와 같은 구조를 사용할 수도 있습니다:
  ``` bash
  myproject/
  ├── manage.py
  ├── requirements.txt  # 패키지 관리 파일
  ├── static/           # 정적 파일 디렉터리
  ├── templates/        # 템플릿 디렉터리
  ├── myapp/
  │   ├── migrations/
  │   ├── __init__.py
  │   ├── views.py
  │   ├── models.py
  │   └── ...
  ├── myproject/
  │   ├── settings.py
  │   ├── urls.py
  │   └── ...
  ```

in my case
  ``` bash
  env_mediaflow
  ├── Include            #Directory
  ├── Lib                #Directory
  ├── Scrupt
  │   ├── activate
  │   ├── python
  │   └── ...
  202412_prj/
  ├── manage.py
  ├── mediaflow/
  │   ├── settings.py
  │   ├── urls.py
  │   └── ...
  ```
이 구조를 통해 앱별 파일과 공용 리소스를 체계적으로 관리할 수 있습니다.
VS Code에서 파일 탐색기를 열고 각 파일의 역할을 이해하면서 프로젝트를 수정할 수 있습니다. 

---

### 3. **디버깅 설정**
#### (1) **디버그 설정 파일 생성**
1. VS Code의 **Run and Debug (디버그)** 탭 클릭.
2. **Create a launch.json file** 선택.
3. **Django**를 선택하면 기본 설정이 자동으로 생성됩니다.

#### (2) **`launch.json` 예제**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Django",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/manage.py",
      "args": ["runserver"],
      "django": true
    }
  ]
}
```

#### (3) **디버깅 실행**
1. 디버그 탭에서 **Django** 설정을 선택.
2. `F5`를 눌러 디버깅 시작.

---

### 4. **디버깅 주요 기능**
- **중단점(Breakpoints)**: 코드의 특정 줄을 클릭하여 중단점을 설정.
- **변수 관찰(Variable Watch)**: 디버깅 중 변수 값 확인.
- **단계 실행(Step Into/Over)**: 한 줄씩 실행하며 코드 흐름 추적.
- **터미널에서 요청 확인**: 디버그 상태에서 Django 서버로 HTTP 요청을 보내고 처리 과정 확인.

---

### 5. **추가 팁**
- **장고 명령 실행**: 터미널에서 아래와 같이 실행 가능.
  ```bash
  python manage.py makemigrations
  python manage.py migrate
  python manage.py runserver
  ```
- **Linting과 Formatting**:
  - **Pylint**와 **Black**을 사용해 코드 품질 관리 및 포맷팅 적용.

---

### 6. **문제 해결**
- **디버깅 작동 안 함**:
  - `settings.py`에서 `DEBUG = True`로 설정 확인.
- **가상 환경 인식 안 됨**:
  - Python 인터프리터를 올바르게 선택했는지 확인.
- **확장 프로그램 작동 오류**:
  - VS Code와 확장 프로그램 최신 업데이트 확인.

---

이 설정을 통해 Django 개발을 효율적으로 진행하고 디버깅 기능을 활용할 수 있습니다. 