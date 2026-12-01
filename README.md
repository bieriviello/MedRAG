# 🏥 MedRAG — Assistente de IA para Documentos de Saúde

Sistema de **RAG (Retrieval-Augmented Generation)** que responde perguntas sobre documentos médicos e de saúde usando **LLMs locais e gratuitos**. O projeto demonstra um pipeline completo de IA Generativa: ingestão de documentos, geração de embeddings, busca vetorial semântica e geração de respostas contextualizadas — com interface web em Streamlit.

> Projeto desenvolvido para demonstrar, na prática, a construção de pipelines de **IA Generativa (GenAI)** com **RAG**, integração com **LLMs**, e otimização de busca semântica.

---

## 🎯 O que este projeto demonstra

- **Pipeline de RAG completo**: chunking → embeddings → busca vetorial → geração aumentada
- **Integração com LLMs** via Ollama (local/gratuito) ou Hugging Face
- **Busca semântica** com embeddings e banco vetorial (ChromaDB)
- **Controle de contexto e prompt engineering** com guardrails básicos
- **Interface web** interativa com Streamlit
- **API REST** opcional com FastAPI

---

## 🧩 Arquitetura

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Documentos │ ──> │  Chunking +  │ ──> │   ChromaDB      │
│  (PDF/TXT)  │     │  Embeddings  │     │  (vetorial)     │
└─────────────┘     └──────────────┘     └─────────────────┘
                                                  │
                                                  ▼
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Resposta  │ <── │     LLM      │ <── │  Busca semântica│
│  + fontes   │     │   (Ollama)   │     │  (top-k chunks) │
└─────────────┘     └──────────────┘     └─────────────────┘
```

---

## 🛠️ Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **LLM** | Ollama (Llama 3.2 / Mistral) — local e gratuito |
| **Embeddings** | sentence-transformers (Hugging Face) |
| **Banco Vetorial** | ChromaDB |
| **Framework RAG** | LangChain |
| **Interface** | Streamlit |
| **API** (opcional) | FastAPI |
| **Linguagem** | Python 3.10+ |

---

## 🚀 Como rodar

### 1. Pré-requisitos

Instale o [Ollama](https://ollama.com/download) e baixe um modelo:

```bash
ollama pull llama3.2
```

### 2. Instale as dependências

```bash
git clone https://github.com/bieriviello/medrag.git
cd medrag
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Adicione documentos

Coloque seus arquivos `.pdf` ou `.txt` na pasta `data/`. O projeto já vem com um documento de exemplo sobre diretrizes de saúde.

### 4. Indexe os documentos

```bash
python app/ingest.py
```

### 5. Rode a interface web

```bash
streamlit run app/web.py
```

Acesse `http://localhost:8501` 🎉

---

## 💡 Exemplos de perguntas

- "Quais são os sintomas mais comuns de hipertensão?"
- "Como deve ser feita a higienização de equipamentos médicos?"
- "Qual a recomendação de armazenamento para os produtos?"

---

## 📂 Estrutura do projeto

```
medrag/
├── app/
│   ├── ingest.py      # Ingestão e indexação dos documentos
│   ├── rag.py         # Pipeline de RAG (busca + geração)
│   ├── web.py         # Interface Streamlit
│   └── api.py         # API REST com FastAPI (opcional)
├── data/              # Documentos fonte (PDF/TXT)
├── requirements.txt
└── README.md
```

---

## 🔐 Guardrails implementados

- O assistente **só responde com base nos documentos** fornecidos (reduz alucinações)
- Quando não encontra contexto relevante, **informa que não tem a resposta** ao invés de inventar
- Exibe as **fontes** usadas em cada resposta para transparência

---

## 📈 Próximos passos

- [ ] Adicionar avaliação de qualidade das respostas (RAGAS)
- [ ] Implementar cache de embeddings
- [ ] Otimização de latência e controle de tokens
- [ ] Suporte a múltiplos idiomas

---

## 👤 Autor

**Gabriel Riviello** — Desenvolvedor Full Stack
[LinkedIn](https://linkedin.com/in/gabriel-riviello-b7b1b81a3) · [GitHub](https://github.com/bieriviello)
