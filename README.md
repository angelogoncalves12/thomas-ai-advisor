
# 🤖 Thomas AI Advisor

![Python](https://img.shields.io/badge/Python-3.10+-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![CustomTkinter](https://img.shields.io/badge/UI-CustomTkinter-1f6aa5?style=for-the-badge)
![Groq](https://img.shields.io/badge/AI-Groq_API-F55036?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Data-Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

Aplicação desktop em Python que combina interface gráfica moderna (**CustomTkinter**) e inteligência artificial (**Groq API**) para atuar como um conselheiro financeiro pessoal. O sistema cruza dados locais de perfil e transações para auxiliar na organização de investimentos, planejamento de quitação de dívidas e análise de gastos.

---

## ✨ Funcionalidades Principais

- **Processamento Assíncrono (`Threading`):** Chamadas à API da Groq rodam em segundo plano, mantendo a interface fluida e responsiva durante a geração de respostas.
- **Análise de Dados Locais:** Consulta rápida ao perfil do investidor (JSON) e ao histórico tabular de movimentações (CSV) diretamente pelo menu lateral (*Ver Perfil* e *Transações*).
- **Acessibilidade e Leitura:** Controle dinâmico de zoom (`A+` / `A-`) e sanitização automática de Markdown complexo para renderização limpa no chat.
- **Privacidade por Design:** Nenhuma informação bancária sensível (senhas, cartões ou chaves PIX) é solicitada ou armazenada, e as credenciais ficam isoladas via `.env`.

---

## 🛠️ Stack & Arquitetura

| Camada | Tecnologia | Papel no Projeto |
| :--- | :--- | :--- |
| **Linguagem** | Python 3.10+ | Lógica principal e concorrência |
| **Interface (GUI)** | CustomTkinter | Janela desktop, tema escuro e controles de visualização |
| **Inteligência Artificial** | OpenAI SDK + Groq | Comunicação com o modelo `openai/gpt-oss-120b` |
| **Manipulação de Dados** | Pandas & JSON | Leitura e estruturação das bases financeiras locais |
| **Segurança** | python-dotenv | Carregamento local da `GROQ_API_KEY` |

---

## 📂 Estrutura do Projeto

```text
thomas-ai-advisor/
├── .env                         # Variáveis de ambiente (Chave da API Groq)
├── requirements.txt             # Dependências do projeto
├── aplication.py                # Ponto de entrada e interface CustomTkinter
├── README.md                    # Documentação do projeto
└── data/                        # Base de dados financeira local
    ├── investidorprofile.json
    ├── perfil_investidor.json
    ├── produtos_financeiros.json
    ├── transacoes.csv
    └── historico_atendimento.csv

```

---

## 🚀 Instalação e Execução

### Pré-requisitos

* **Python 3.10** ou superior instalado.
* Uma chave de API gratuita gerada na **Groq Cloud Console**.

### Passo a Passo

1. **Clone o repositório:**
```bash
git clone https://github.com/angelogoncalves12/thomas-ai-advisor.git
cd thomas-ai-advisor

```


2. **Crie e ative um ambiente virtual:**
* **Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate

```


* **Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1

```




3. **Instale as dependências:**
```bash
pip install -r requirements.txt

```


4. **Configure o arquivo `.env` na raiz do projeto:**
```env
GROQ_API_KEY=sua_chave_groq_aqui
GROQ_MODEL=openai/gpt-oss-120b

```


> ⚠️ **Nota:** A aplicação exige a variável `GROQ_API_KEY` configurada no `.env` para inicializar. Certifique-se de manter o `.env` no `.gitignore`.


5. **Execute a aplicação:**
```bash
python aplication.py

```
