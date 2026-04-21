# GEMINI.md - AI_PROJECT

## 1. 프로젝트 개요
이 프로젝트는 이미지 속의 텍스트를 추출하고 사용자의 질문에 답변하는 AI 분석 서버입니다. Python 3.12를 기반으로 하며, 설정에 따라 OpenAI GPT-4o 또는 로컬 Ollama 모델을 유연하게 선택하여 작동합니다.

## 2. 핵심 기술 스택 및 아키텍처
- **언어:** Python 3.12.10
- **프레임워크:** FastAPI (Uvicorn 서빙)
- **AI 모델:**
  - **Ollama:** 로컬 `gemma4:e2b` 모델 사용
  - **OpenAI:** `gpt-4o` 모델 사용
- **설정 관리:** `.env` 파일을 통한 `USE_MODEL` 스위칭 ("OLLAMA" 또는 "GPT")

## 3. 코딩 컨벤션 (Strict)
- **명명 규칙:** 모든 변수 및 함수 이름은 `camelCase`를 사용합니다.
- **반복문:** 리스트 컴프리헨션을 피하고, 명시적인 `for` 루프를 사용합니다.
- **주석 및 문서화:** 함수 시작 부분에 `""" 함수 설명 """`을 필수적으로 포함합니다.
- **에러 처리:** `try-except` 블록을 활용하여 안정성을 확보합니다.

## 4. 빌드 및 실행 가이드
- **필수 패키지 설치:**
  ```bash
  pip install fastapi uvicorn ollama openai python-multipart python-dotenv
  ```
- **서버 실행:**
  `analysis_server.ipynb` 파일을 열고 셀을 순서대로 실행하면 `http://127.0.0.1:8000`에서 서버가 구동됩니다.
- **API 사용법:**
  - **Endpoint:** `POST /analyze`
  - **Parameters:**
    - `question` (Form data): 이미지에 대한 질문
    - `file` (Upload file): 분석할 이미지 파일

## 5. 주요 파일 구성
- `analysis_server.ipynb`: FastAPI 서버 로직 및 모델 연동 구현
- `.env`: 모델 선택 및 API 키 설정 파일
- `GEMINI.md`: 프로젝트 가이드 및 명령 체계 (본 파일)
