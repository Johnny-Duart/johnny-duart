# Olá, eu sou o Jonathan Duarte 👋

Desenvolvedor com foco em **back-end**, **IA aplicada** e sistemas com regra de negócio complexa. Trabalho com **Python** (Django, DRF, Flask) e **TypeScript** (Next.js, React), modelo bancos **SQL** e escrevo **testes automatizados**.

Curso Ciência da Computação na Anhanguera (conclusão em 2028) e, em paralelo, o técnico em Manutenção e Suporte em Informática no João XXIII (conclusão em 2027), que me deu base em hardware, sistemas operacionais e redes. Hoje estagio em suporte de TI e busco **estágio em desenvolvimento de software, dados ou IA**.

---

## 🚚 Em destaque: TMS para uma transportadora (freelance)

Sistema de gestão de transportes construído do zero para uma transportadora do RS. **Código privado** por conter dados do cliente. Demonstração disponível em entrevista.

**O que o sistema faz**
- Emissão de **CT-e e MDF-e** integrada à SEFAZ via API da Fiscal Contora, com geração do DACTE em PDF, cancelamento e carta de correção
- Emissão de **CIOT** pela API da NDD Cargo e cálculo do **piso mínimo de frete da ANTT**, distância e pedágios
- Regras fiscais: cálculo de **ICMS** e **CFOP** conforme a UF de origem e destino
- **Financeiro**: títulos, caixa, comissões e DRE
- **Controle de acesso** por empresa, filial e papel (RBAC), autenticação JWT e log de auditoria

**Como foi construído**
- Next.js 14 (App Router e rotas de API) + TypeScript + React
- PostgreSQL com Prisma (migrations e seed) e validação com Zod
- **40 arquivos de teste com Vitest.** As rejeições da SEFAZ encontradas viraram testes de regressão
- Docker (build multi-stage) e deploy na Vercel

---

## 🚀 Outros projetos

### 🤖 [Oráculo IA](https://github.com/Johnny-Duart/Oraculo_IA): chatbot com RAG + WhatsApp
Base de conhecimento montada a partir de sites, PDFs e textos, consultada pela web ou pelo WhatsApp.
- RAG com LangChain, FAISS e Ollama (chunking com overlap e busca por MMR)
- Processamento em segundo plano com Django Q e webhook da Evolution API
- 72 testes automatizados (funcionais e de segurança)

`Python` `Django` `LangChain` `FAISS` `Ollama` `Docker`

### 🏥 [Sistema Clínico Multi-Tenant](https://github.com/Johnny-Duart/Sistema-Clinico-Multitenant): agendamento para clínicas
Projeto em dupla. Fui responsável pelo back-end.
- API em Django REST Framework com isolamento de dados por clínica
- Cálculo em tempo real dos horários livres e bloqueio de agendamento duplicado garantido pelo banco, mesmo com requisições simultâneas
- Autenticação JWT e 36 testes automatizados

`Python` `Django REST Framework` `JWT` `React`

### 🌶️ [Flask Blog API](https://github.com/Johnny-Duart/flask-blog-api)
API REST em camadas com JWT, controle de acesso por papéis, documentação Swagger e testes com Pytest.

`Python` `Flask` `SQLAlchemy` `Pytest`

### 📊 [Análise Anatel](https://github.com/Johnny-Duart/Analise-Anatel)
Análise exploratória de dados públicos da telefonia móvel no Brasil.

`Python` `Pandas` `Matplotlib`

---

## 🛠️ Stack

- **Back-end:** Python, Django, DRF, Flask, TypeScript, Next.js (API Routes)
- **Banco de dados:** PostgreSQL, SQLite, Prisma, SQLAlchemy
- **Testes:** Pytest, Vitest
- **IA:** LangChain, FAISS, Ollama, RAG
- **Front-end:** React, Tailwind CSS
- **Ferramentas:** Git, GitHub, Docker

---

## 🤝 Contato

- **LinkedIn:** [Jonathan Duarte](https://www.linkedin.com/in/johnny-duart/)
- **E-mail:** devjonathanduarte@gmail.com
