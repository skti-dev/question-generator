# Gerador de Questões BNCC

Gera questões de múltipla escolha para o 4º ano do ensino fundamental a partir dos códigos de habilidade da BNCC, com validação por um segundo modelo.

![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776ab?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-interface-ff4b4b?logo=streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-GPT--4o%20mini-1c3c3c?logo=langchain&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

![Tela inicial com a escolha da matéria, dos códigos e da quantidade de questões](docs/images/inicio.png)

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Ferramenta para professores montarem questões de Matemática, Português e Ciências. Roda na sua máquina, precisa de uma chave da API da OpenAI (uso cobrado pela OpenAI) e de uma senha de acesso definida por você. Revise as questões antes de usá-las: a validação também é feita por IA.

| Facilidade de uso | Status |
|---|---|
| Baixa e instala | Funcional |

## Funcionalidades

- Geração por código de habilidade, com 60 códigos do 4º ano (Matemática, Ciências e Português).
- Um segundo modelo avalia o alinhamento de cada questão, com nota de confiança e comentário.
- Regeneração das questões rejeitadas.
- Cache em SQLite, com histórico, detecção de questões parecidas e botão para limpar.
- Seleção, exclusão e exportação em JSON.
- Acesso protegido por senha.

## Imagens

| Análise de uma questão aprovada | Questão rejeitada na validação |
|---|---|
| ![Questão de matemática com gabarito, confiança e comentário](docs/images/analise.png) | ![Questão rejeitada com motivo, sugestões e botão de regenerar](docs/images/rejeitadas.png) |
| **Questões geradas** | **Histórico** |
| ![Tabela com as ações de selecionar, excluir e exportar](docs/images/tabela.png) | ![Histórico das questões guardadas no cache](docs/images/historico.png) |

## Como usar

### Rodar localmente

Requisitos: [Python](https://www.python.org/) 3.10 ou mais novo, pip e uma [chave da API da OpenAI](https://platform.openai.com/api-keys).

```bash
git clone https://github.com/skti-dev/question-generator.git
cd question-generator
python -m venv .venv
source .venv/bin/activate   # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # preencha OPENAI_API_KEY e APP_PASSWORD
streamlit run app.py
```

Abra http://localhost:8501 e entre com a senha definida em `APP_PASSWORD`.

| Comando | O que faz |
|---|---|
| `streamlit run app.py` | Inicia a interface |
| `python test_logic.py` | Testa a distribuição de questões, sem chamar a API |
| `python test_pipeline.py` | Testa o pipeline (usa a chave da OpenAI) |
| `python scripts/extract_from_mapping.py` | Recria o JSON de habilidades a partir da planilha |

## Configuração

```bash
cp .env.example .env
```

| Variável | Obrigatória | Para que serve |
|---|---|---|
| `OPENAI_API_KEY` | Sim | Geração e validação das questões |
| `APP_PASSWORD` | Sim | Senha da interface; sem ela o app não abre |
| `LANGSMITH_TRACING` | Não | `true` envia os traces ao LangSmith |
| `LANGSMITH_API_KEY` | Não | Chave do LangSmith |
| `LANGSMITH_PROJECT` | Não | Nome do projeto no LangSmith |

## Stack

- [Streamlit](https://streamlit.io/)
- [LangChain](https://www.langchain.com/) com `gpt-4o-mini`
- Pydantic, Pandas e openpyxl
- SQLite

## Estrutura

```
app.py             # interface Streamlit
pipeline.py        # geração e orquestração
cache_manager.py   # cache em SQLite
chains/            # chains por matéria e validador
models/            # esquemas Pydantic
ui/                # componentes da interface
utils/             # exportação
data/              # mapeamento de habilidades da BNCC
scripts/           # extração e coleta dos códigos
```

## Créditos e avisos

- Habilidades: [Base Nacional Comum Curricular](https://basenacionalcomum.mec.gov.br/) (MEC). Projeto independente, sem vínculo com o MEC.
- As questões aparecem no app [bncc-frontend](https://github.com/skti-dev/bncc-frontend), por meio da API [bncc-backend](https://github.com/skti-dev/bncc-backend).

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE).

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
