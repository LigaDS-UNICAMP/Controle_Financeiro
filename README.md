# 💰 Controle Financeiro — Liga de Data Science

![Status](https://img.shields.io/badge/Status-MVP%20Funcional-brightgreen)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B)
![Liga DS](https://img.shields.io/badge/Liga%20de%20Data%20Science-FCA%20%2F%20UNICAMP-red)

## 📋 Resumo Executivo

Este projeto consiste em uma aplicação web interativa desenvolvida em **Python** e **Streamlit** para automatizar o controle financeiro, a prestação de contas e o acompanhamento de metas da **Liga de Data Science (FCA / UNICAMP)**. Conectado diretamente a uma base privada no **Google Sheets** via conta de serviço (`gspread`), o sistema processa receitas, despesas, saldo acumulado e taxa de inadimplência de mensalidades, exibindo indicadores executivos em um painel protegido por senha para uso exclusivo da Diretoria.

---

## 🎯 Contexto e Objetivos

A gestão financeira de organizações estudantis frequentemente depende de planilhas manuais descentralizadas, o que dificulta a visualização rápida do fluxo de caixa, o controle de pagamentos recorrentes dos membros e a transparência na passagem de gestão.

**Perguntas norteadoras:**
- Qual é o saldo líquido atual em caixa e como o fluxo financeiro evoluiu ao longo dos meses da gestão?
- Qual o percentual de adimplência e inadimplência das mensalidades dos membros ativos?
- Quais categorias de receitas e despesas concentram a maior movimentação financeira da Liga?
- O planejamento orçamentário está dentro das metas definidas pela Diretoria?

**Objetivos do projeto:**
1. Integrar uma planilha privada do Google Sheets como banco de dados centralizado e seguro via autenticação Google Cloud (`Service Account`).
2. Automatizar o tratamento, limpeza e agregação de lançamentos financeiros e registros de mensalidades.
3. Disponibilizar KPIs de caixa (receitas, despesas, saldo e inadimplência) e gráficos interativos em um dashboard Streamlit.
4. Garantir controle de acesso restrito à Diretoria por meio de autenticação via variáveis de ambiente / segredos (`st.secrets`).

---

## 📁 Estrutura do Repositório

```text
├── .streamlit/
│   └── secrets.toml                  # Credenciais privadas (Google Service Account e senha de acesso) [ignorado no Git]
├── app.py                            # Aplicação principal em Streamlit (interface, autenticação e visualizações)
├── src/                              # Módulos de conexão com Google Sheets e tratamento de dados
├── .gitignore
├── README.md
└── requirements.txt
```
*(Nota: ajuste os nomes dos arquivos/pastas acima caso seu repositório utilize uma organização específica, como `main.py` ou `utils.py`.)*

---

## 🏃 Sprints

- [x] **Sprint 1 — Levantamento de Requisitos e Estruturação da Base:** Definição das regras de negócio da Diretoria Financeira, padronização das abas de lançamentos e mensalidades no Google Sheets e configuração da conta de serviço no Google Cloud.
- [x] **Sprint 2 — Conexão, Tratamento de Dados e Regras de Negócio:** Implementação da leitura segura via `gspread` / `google-auth`, limpeza de tipos monetários e datas, e cálculo automático de saldo, receitas, despesas e status de mensalidades.
- [x] **Sprint 3 — Desenvolvimento do Dashboard em Streamlit:** Criação da tela de login protegida por senha, cartões de KPIs financeiros, filtros temporais e gráficos interativos de fluxo de caixa e categorias.
- [ ] **Sprint 4 — Testes com a Diretoria e Deploy:** Validação dos números com o histórico da gestão, ajustes de usabilidade e publicação na Streamlit Community Cloud.
- [ ] **Sprint 5 — Documentação Final e Passagem de Gestão:** Finalização do manual de uso, atualização de credenciais e apresentação oficial para a Liga.

---

## 💡 Funcionalidades e Destaques Técnicos

1. **Integração Direta sem Banco Pago:** Utiliza o próprio Google Sheets como camada de persistência para que membros da Diretoria possam lançar movimentações de forma familiar, enquanto o Python realiza toda a camada analítica em tempo real.
2. **Segurança e Privacidade de Dados:** A planilha permanece privada; o acesso ocorre exclusivamente via credenciais JSON armazenadas em `st.secrets` (nunca versionadas no GitHub), somado a uma camada de autenticação por senha na interface.
3. **Monitoramento de Mensalidades:** Cruzamento automático entre membros ativos e pagamentos confirmados, destacando pendências e facilitando a cobrança recorrente.
4. **Visualização Executiva:** Consolidação de entradas vs. saídas por período e categoria, substituindo conferências manuais demoradas durante reuniões de diretoria.

> **Nota de segurança:** Nunca suba o arquivo `.streamlit/secrets.toml` ou chaves `.json` da conta de serviço para o repositório público. Utilize o gerenciador de *Secrets* da plataforma de hospedagem ao realizar o deploy.

---

## 🚀 Como Executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/LigaDS-UNICAMP/](https://github.com/LigaDS-UNICAMP/)<Nome-Do-Repositorio>.git
   cd <Nome-Do-Repositorio>
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # Linux/macOS:
   source venv/bin/activate
   # Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as credenciais locais:**
   Crie o arquivo `.streamlit/secrets.toml` contendo a senha do painel e as chaves da conta de serviço do Google Cloud com permissão de leitura na planilha.

5. **Execute a aplicação Streamlit:**
   ```bash
   streamlit run app.py
   ```

---

## 👥 Equipe

- **<!-- TODO: Nome Completo -->** — Desenvolvimento / Diretoria Financeira <!-- TODO: adicionar link do GitHub e LinkedIn -->
- **<!-- TODO: Nome Completo -->** — Desenvolvimento / Análise de Dados <!-- TODO: adicionar link do GitHub e LinkedIn -->
