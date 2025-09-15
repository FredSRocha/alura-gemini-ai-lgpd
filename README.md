Este projeto implementa um chatbot especializado na Lei Geral de Proteção de Dados (LGPD) do Brasil, utilizando um fluxo de trabalho avançado com Retrieval-Augmented Generation (RAG) e orquestração de agentes com LangGraph. O chatbot é capaz de responder a perguntas sobre a LGPD, citando as fontes de um documento base, e classificar as intenções do usuário para determinar a melhor forma de proceder.

## Visão Geral

O notebook `rag_lgpd.ipynb` demonstra a construção de um sistema de perguntas e respostas (Q\&A) que utiliza o poder dos Grandes Modelos de Linguagem (LLMs) do Google (Gemini) combinado com uma base de conhecimento externa (um arquivo PDF sobre a LGPD). A arquitetura RAG permite que o modelo consulte informações específicas em um documento para fornecer respostas precisas e contextualizadas.

Além disso, o projeto utiliza o LangGraph para criar um agente com um fluxo de trabalho condicional. Esse agente primeiro realiza uma "triagem" da pergunta do usuário para decidir a ação apropriada:

1.  **Resolver Automaticamente:** Para perguntas diretas sobre a LGPD.
2.  **Pedir Mais Informações:** Para questões vagas ou ambíguas.
3.  **Abrir um Chamado:** Para solicitações que exigem intervenção humana, como pedidos de aprovação ou análise de incidentes.

## Arquitetura do Agente

O fluxo de trabalho do agente é definido como um grafo de estados, onde cada nó representa uma ação e as arestas representam as transições condicionais com base no estado atual.

```mermaid
graph TD
    A[Início] --> B{Triagem da Pergunta};
    B -- "AUTO_RESOLVER" --> C{Busca no RAG};
    B -- "PEDIR_INFO" --> D[Pedir Mais Informações];
    B -- "ABRIR_CHAMADO" --> E[Abrir Chamado];
    C -- "Sucesso" --> F[Gerar Resposta com Citações];
    C -- "Falha" --> G{Analisar Pergunta por Palavras-chave};
    G -- "Contém 'aprovação', 'exceção', etc." --> E;
    G -- "Não Contém Palavras-chave" --> D;
    D --> H[Fim];
    E --> H;
    F --> H;
```

## Funcionalidades

  - **Integração com Gemini:** Utiliza o modelo `gemini-pro` do Google para geração de texto e embeddings.
  - **Sistema RAG:**
      - Carrega documentos PDF como base de conhecimento (`PyMuPDFLoader`).
      - Divide os documentos em chunks otimizados (`RecursiveCharacterTextSplitter`).
      - Cria embeddings dos chunks e os armazena em um vector store em memória (`FAISS`).
      - Realiza buscas por similaridade para encontrar os trechos mais relevantes para a pergunta do usuário.
  - **Agente com LangGraph:**
      - **Nó de Triagem:** Classifica a intenção do usuário.
      - **Nós de Ação:** Executa a lógica para cada intenção (RAG, pedir informações, abrir chamado).
      - **Arestas Condicionais:** Direciona o fluxo com base nos resultados de cada nó.
  - **Citações de Fonte:** A resposta gerada pelo RAG inclui citações do documento e da página de onde a informação foi extraída.

## Tecnologias Utilizadas

  - **Python 3**
  - **Jupyter Notebook**
  - **LangChain:** Para a construção das cadeias de RAG e integração com o LLM.
  - **LangGraph:** Para a criação e orquestração do fluxo do agente.
  - **Google Generative AI:** Para acesso aos modelos Gemini.
  - **FAISS:** Para a criação do vector store e buscas por similaridade.
  - **PyMuPDF:** Para o carregamento de documentos PDF.

## Como Executar o Projeto

### Pré-requisitos

  - Python 3.8 ou superior.
  - Uma chave de API do Google Generative AI. Você pode obter uma no [Google AI Studio](https://aistudio.google.com/app/apikey).

### Instalação

1.  **Clone o repositório:**

    ```bash
    git clone https://github.com/seu-usuario/seu-repositorio.git
    cd seu-repositorio
    ```

2.  **Instale as dependências:**
    O notebook já inclui os comandos para instalar todas as bibliotecas necessárias:

    ```python
    !pip install -q --upgrade langchain langchain-google-genai google-generativeai
    !pip install -q --upgrade langchain_community faiss-cpu langchain-text-splitters pymupdf
    !pip install -q --upgrade langgraph
    ```

### Configuração

1.  **Adicione sua Chave de API:**
    No notebook, você precisará configurar sua chave de API do Google. Se estiver usando o Google Colab, a maneira recomendada é através dos "Secrets".

      - No painel esquerdo do Colab, clique no ícone de chave (Secrets).
      - Adicione um novo secret com o nome `GEMINI_API_KEY` e cole sua chave no campo de valor.
      - Certifique-se de que a opção "Notebook access" esteja ativada.

2.  **Adicione o Documento da LGPD:**

      - Faça o upload do arquivo `LGPD_ Fundamentos, Escopo e Princípios.pdf` (ou qualquer outro PDF que desejar usar como base de conhecimento) para o mesmo diretório onde o notebook está sendo executado. O código está configurado para carregar todos os arquivos `.pdf` presentes no diretório `/content/`.

### Execução

1.  Abra o notebook `rag_lgpd.ipynb` em um ambiente Jupyter (como o Google Colab).
2.  Execute as células em ordem.
3.  Na seção de testes, você pode modificar a lista `testes` com as perguntas que deseja fazer ao chatbot.
4.  Execute a célula final para ver as respostas do agente, incluindo a decisão da triagem, a resposta final e as citações.

**Exemplo de Saída:**

```
PERGUNTA: Quais são os fundamentos da LGPD?
DECISÃO: AUTO_RESOLVER | URGÊNCIA: BAIXA | AÇÃO FINAL: AUTO_RESOLVER
RESPOSTA: Os fundamentos da LGPD, segundo o Art. 2º da Lei, são:
* O respeito à privacidade [Art. 2, I].
* A livre iniciativa, a livre concorrência e a defesa do consumidor [Art. 2, VI].
* Os direitos humanos, o livre desenvolvimento da personalidade, a dignidade e o exercício da cidadania pelas pessoas naturais [Art. 2, VII].
CITAÇÕES:
 - Documento: LGPD_ Fundamentos, Escopo e Princípios.pdf, Página: 1
   Trecho: Fundamentos, Escopo e Princípios da Lei 13.709 Lei Geral de Proteção de Dados Pessoais (LGPD) Fundamentos da LGPD A disc
 - Documento: LGPD_ Fundamentos, Escopo e Princípios.pdf, Página: 2
   Trecho: excetuada do disposto no inciso I do Art. 3º [§ 2º]. Princípios da LGPD As atividades de tratamento de dados pessoais deverão observar a boa-fé e os seguintes princípios [Art. 6º]: ●​ Fin
```
### Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.
