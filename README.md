# Mini RAG – Assistente Inteligente com Hugging Face

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU_USUARIO_GITHUB/mini-rag-huggingface/blob/main/rag_huggingface.ipynb)

Projeto da disciplina de Inteligência Artificial · Tema: **RAG (Retrieval-Augmented Generation)**

## Descrição
Aplicação em Python que responde perguntas em português sobre o ecossistema Hugging Face. Ela recupera trechos de uma pequena base de conhecimento, usa um modelo de linguagem para gerar a resposta e informa as fontes dos trechos usados.

## Objetivo
Demonstrar na prática como combinar **busca semântica** com um **modelo de linguagem** para gerar respostas fundamentadas em documentos, usando apenas modelos gratuitos do Hugging Face em CPU.

## Problema que o projeto resolve
Modelos de linguagem podem estar desatualizados, inventar informações (alucinações) e não indicam de onde tiraram a resposta. No RAG, o modelo recebe no momento da pergunta trechos relevantes de uma base de documentos, e a aplicação pode mostrar as fontes.

## Como o RAG funciona
1. **Indexação:** os documentos são divididos em *chunks* e cada chunk vira um *embedding* (vetor numérico).
2. **Recuperação:** a pergunta também vira um embedding; os 3 chunks mais similares (cosseno) são selecionados.
3. **Geração:** os chunks entram no prompt como contexto e o modelo gera a resposta.
4. **Fontes:** a aplicação lista as fontes dos chunks recuperados.

## Arquitetura
```
Documentos → Chunks → Embeddings → Busca por similaridade → Prompt (contexto + pergunta) → LLM → Resposta + Fontes
```

## Tecnologias e bibliotecas
Python · Google Colab / Jupyter · `sentence-transformers` · `transformers` · `torch` · `numpy`

| Etapa | Modelo |
|---|---|
| Embeddings | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (suporta português; no lugar do `all-MiniLM-L6-v2`, voltado ao inglês) |
| Geração | `google/flan-t5-small` |

## Como executar
**Google Colab:** clique no botão acima e use *Ambiente de execução → Executar tudo*.

**Localmente:**
```bash
pip install -r requirements.txt
jupyter notebook rag_huggingface.ipynb
```
Na primeira execução, os modelos (cerca de 780 MB no total) são baixados do Hugging Face. Não é necessária chave de API.

## Resultados obtidos
Resultados da execução real do notebook (CPU, Google Colab):

- **Recuperação:** nas 5 perguntas de teste, o trecho mais similar veio da fonte esperada (5/5). Exemplo: para "O que é o Hugging Face Hub?", as similaridades dos 3 trechos foram 0,755, 0,169 e 0,131.
- **Teste de fundamentação:** para a pergunta "Quantos trechos o projeto Mini RAG recupera para cada pergunta?", o modelo **sem** RAG respondeu *"How many files or projects are needed for each project?"* (inglês, sem relação). **Com** RAG, a resposta reproduziu a informação da base: *"…usa trechos com no máximo 300 caracteres e recupera os 3 trechos mais similares para cada pergunta."*
- **Exemplo de resposta:** "Qual formato a biblioteca Datasets usa?" → *"Apache Arrow, que permite trabalhar com bases grandes sem carregar tudo na memória. Também oferece o modo streaming para ler dados sob demanda."* (fonte: Datasets).

**Limitações observadas:** o `flan-t5-small` tende a copiar trechos do contexto e perde alguns acentos (ex.: "funço", "pblicos"). Na pergunta "Por que o tokenizador deve combinar com o modelo?", a resposta não respondeu à pergunta, embora o trecho correto tenha sido recuperado. A base tem só 7 documentos e a avaliação é qualitativa. Detalhes completos no notebook.

## Estrutura dos arquivos
```
mini-rag-huggingface/
├── README.md
├── rag_huggingface.ipynb      # código e resultados da execução
├── apresentacao_rag.pdf       # apresentação (3 slides)
├── requirements.txt
└── .gitignore
```

## Referências
- Lewis, P. et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* NeurIPS 2020. arXiv:2005.11401.
- Reimers, N.; Gurevych, I. *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks.* EMNLP 2019. arXiv:1908.10084.
- Chung, H. W. et al. *Scaling Instruction-Finetuned Language Models.* 2022. arXiv:2210.11416.
- Documentação oficial Hugging Face: [Hub](https://huggingface.co/docs/hub), [Transformers](https://huggingface.co/docs/transformers), [Datasets](https://huggingface.co/docs/datasets), [Tokenizers](https://huggingface.co/docs/tokenizers).
- [Sentence Transformers](https://www.sbert.net).

## Integrantes
- Vitor Hugo Ferreira Mazarotto · USCS – Universidade de São Caetano do Sul
