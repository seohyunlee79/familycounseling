# 가족상담 프로그램

가족 간 대화와 상담 진행을 돕는 프로그램을 만들기 위한 프로젝트입니다.
현재는 개발 환경과 작업 규칙을 설정하는 단계입니다.

## 개발 환경

- Python 3
- VS Code 확장: Python, Pylance
- 외부 패키지는 필요해질 때만 추가합니다.

Python을 설치한 뒤 PowerShell에서 프로젝트 폴더로 이동해 가상환경을 만듭니다.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
```

PowerShell에서 가상환경 활성화가 제한되면 다음처럼 가상환경의 Python을 직접 실행할 수 있습니다.

```powershell
.\.venv\Scripts\python.exe --version
```

VS Code에서 Python 및 Pylance 확장을 설치하고, Python 인터프리터로 프로젝트의 `.venv`를 선택하세요.

## 폴더 안내

- `input/`: 참고 자료. 실제 내담자 정보는 넣지 않습니다.
- `work/`: 작업 중인 문서와 임시 자료.
- `output/`: 확인이 끝난 결과물.
- `docs/`: 프로젝트 설명과 사용 문서.
- `lol.py`: 사용자가 제공한 파일. 환경 설정 중에는 변경하지 않았습니다.

## 개인정보 및 안전

실제 상담 기록, 가족 구성원의 연락처, 건강 정보 등 민감한 정보는 개발용 파일이나 GitHub에 저장하지 마세요.
개발과 테스트에는 가상의 예시만 사용합니다. 이 프로그램은 전문 상담이나 진단을 대신하지 않습니다.
