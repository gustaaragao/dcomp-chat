## Todo List

Este projeto está sendo desenvolvido em etapas. Abaixo, o status atual das tarefas:

### Fase 1: Engenharia de Dados & Ingestão (ETL)
O foco inicial é garantir que os documentos (PPCs) sejam lidos corretamente, preservando tabelas e hierarquia.

- [ ] **Coleta de Dados**
    - [ ] Baixar os PDFs oficiais dos PPCs.
    - [ ] Organizar arquivos na pasta `/data`.
- [ ] **Parsing & Processamento**
    - [ ] Configurar ambiente Python (`venv` + `requirements.txt`).
    - [ ] Implementar script de leitura (`ingest.py`) utilizando **Docling** ou **LlamaParse** para extração de tabelas complexas.
    - [ ] Implementar chunking semântico (respeitando cabeçalhos e seções dos regulamentos).
- [ ] **Indexação Vetorial**
    - [ ] Gerar embeddings (vetores) usando modelo local (HuggingFace/Sentence-Transformers) ou API (OpenAI).
    - [ ] Persistir os dados no **ChromaDB** localmente.

### Fase 2: Backend & API (FastAPI)
Construção da API que servirá como cérebro do chatbot, conectando o banco vetorial ao LLM.

- [ ] **Estrutura da API**
    - [ ] Inicializar projeto **FastAPI**.
    - [ ] Criar rota de health check (`GET /`).
- [ ] **Motor de RAG (Retrieval-Augmented Generation)**
    - [ ] Carregar o índice persistente do ChromaDB no startup da aplicação.
    - [ ] Configurar o **LlamaIndex Retriever** (testar Hybrid Search para melhorar precisão).
    - [ ] Configurar o LLM (Groq/Llama3 ou OpenAI) para geração de respostas.
- [ ] **Endpoints**
    - [ ] Criar rota `POST /chat` recebendo a pergunta e retornando a resposta em streaming.
    - [ ] **Feature:** Incluir metadados das fontes (nº da página e nome do documento) na resposta JSON.

### Fase 3: Frontend & Experiência do Usuário
Interface visual para que alunos e professores interajam com o sistema.

- [ ] **Interface de Chat**
    - [ ] Criar aplicação (Streamlit para MVP ou React/Next.js para versão final).
    - [ ] Implementar componente de input de texto e histórico de chat.
- [ ] **Visualização de Fontes**
    - [ ] Exibir "chips" ou notas de rodapé citando o documento original (Ex: *"Fonte: PPC de C.C., pág. 42"*).
- [ ] **Refinamentos**
    - [ ] Adicionar sugestões de perguntas iniciais (Onboarding).
    - [ ] Tratamento de erro (quando o bot não souber a resposta).

### Fase 4: DevOps & Documentação
Preparação para compartilhar o projeto e facilitar o uso por terceiros.

- [ ] **Documentação**
    - [ ] Escrever `README.md` com instruções de instalação e uso.
    - [ ] Documentar exemplos de perguntas suportadas.
- [ ] **Deploy & Containerização**
    - [ ] Criar `Dockerfile` para a API.
    - [ ] Criar `docker-compose.yml` orquestrando API e ChromaDB (opcional).