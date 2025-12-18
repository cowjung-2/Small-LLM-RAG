# Local Note Assistant (On-device Small LLM + RAG)

## 1. 프로젝트 소개
인터넷 없이 로컬 PC에서만 동작하는 개인 노트 비서입니다.
내 노트(회의록/공부/업무 정리)를 저장하고, 질문하면 관련 근거 문단을 찾아 답변(RAG)합니다.

## 2. 핵심 기능
- 노트 작성/업로드 및 저장(SQLite)
- 노트 청킹 → 임베딩 → FAISS 인덱싱
- 질문 → Top-K 근거 검색 → 답변 생성(RAG)
- 답변에 근거(노트 제목/문단) 표시
- 노트 요약/키워드/TODO 추출

## 3. 기술 스택
- Python, Streamlit
- FAISS, SQLite
- 로컬 LLM: Ollama(권장) 또는 llama.cpp
- 임베딩: 로컬 임베딩 모델(예: Ollama embeddings 또는 sentence-transformers)

## 4. 실행 방법
```bash
conda create -n note_rag python=3.10 -y
conda activate note_rag
pip install -r requirements.txt
streamlit run app/streamlit_app.py
