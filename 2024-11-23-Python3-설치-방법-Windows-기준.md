### Python 3 설치 방법 (Windows 기준)

Python 3를 Windows에 설치하기 위한 단계는 다음과 같습니다. 아래 가이드는 Python 공식 웹사이트에서 최신 버전을 다운로드하고 설치하는 과정을 설명합니다.

---

#### 1. Python 다운로드
1. **Python 공식 웹사이트** 방문:
   - [https://www.python.org/](https://www.python.org)로 이동합니다.
2. **Downloads** 탭 클릭:
   - 사이트 상단 메뉴에서 **Downloads**를 클릭하고, 자동으로 감지된 "Windows용 최신 버전"을 다운로드합니다.
   - 또는 직접 필요한 버전을 선택해서 다운로드할 수도 있습니다.

---

#### 2. Python 설치 실행
1. 다운로드한 `.exe` 파일을 실행합니다.
2. **설치 옵션 선택**:
   - "Add Python 3.x to PATH" 체크박스를 **반드시 선택**하세요. 이를 통해 커맨드라인에서 Python을 쉽게 실행할 수 있습니다.
   - "Customize installation"을 선택해 설치 경로 및 옵션을 설정할 수도 있습니다.

3. **Install Now** 클릭:
   - 기본 옵션으로 설치를 시작합니다.
   - "Advanced Options"에서는 경로 설정, pip 설치 등을 추가로 설정할 수 있습니다.

---

#### 3. 설치 확인
1. 설치가 완료되면, **커맨드 프롬프트(CMD)** 또는 **PowerShell**을 열어 Python이 정상적으로 설치되었는지 확인합니다.
2. 다음 명령어를 실행:
   ```cmd
   python --version
   ```
   또는
   ```cmd
   python3 --version
   ```
   - Python 버전이 출력되면 설치 성공.

---

#### 4. pip 설치 확인 (패키지 관리 도구)
1. `pip`는 기본적으로 Python 설치 시 함께 설치됩니다.
2. pip 설치 상태 확인:
   ```cmd
   pip --version
   ```
3. 최신 버전으로 업데이트:
   ```cmd
   python -m pip install --upgrade pip
   ```

---

#### 5. 테스트 코드 실행
1. Python 실행 확인:
   ```cmd
   python
   ```
2. Python 대화형 쉘에서 간단한 코드 실행:
   ```python
   print("Hello, Python!")
   ```
   - 출력이 정상적으로 표시되면 설치가 완료된 것입니다.

---

### 문제 해결
- **Python 명령어 인식 안 됨**:
  - 환경 변수(PATH)가 제대로 설정되지 않은 경우, 설치 경로를 수동으로 PATH에 추가해야 합니다.
  - 설치 경로 예시: `C:\Users\<사용자 이름>\AppData\Local\Programs\Python\Python3x`

- **설치 중 에러 발생**:
  - 설치 파일이 손상된 경우, 파일을 다시 다운로드하거나 관리자 권한으로 설치를 시도하세요.


- **pip 업데이트 중 에러 발생**
  ```cmd
  > python.exe -m pip install --upgrade pip
  ...
  ERROR: Could not install packages due to an OSError: [WinError 5] 액세스가 거부되었습니다: 'C:\\Python39\\Lib\\site-packages\\pip\\__init__.py'
Consider using the `--user` option or check the permissions.
  ...

  > python.exe -m pip install --upgrade --user pip
  Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 23.2.1
    Uninstalling pip-23.2.1:
      Successfully uninstalled pip-23.2.1
   Successfully installed pip-24.3.1
  ```
---

### 참고 자료
- [[Python 공식 다운로드 페이지](https://www.python.org/downloads/)](https://www.python.org/downloads/)
- [[Python 환경 변수 설정 가이드](https://docs.python.org/3/using/windows.html)](https://docs.python.org/3/using/windows.html)