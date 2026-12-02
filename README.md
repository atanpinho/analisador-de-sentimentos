# 🧠 EU E IA — ANALISANDO E CONSTRUINDO PROJETOS

> *"Repetição não é regressão, é a consolidação do domínio técnico."*

Este repositório contém o código-fonte do **Analisador de Sentimentos**, um projeto prático desenvolvido e documentado no e-book "EU E IA".

A aplicação utiliza Inteligência Artificial para analisar sentimentos presentes em textos enviados pelo usuário, apresentando o resultado por meio de uma interface web.

O projeto representa uma etapa prática de aprendizado e integração entre programação Python, desenvolvimento web e Inteligência Artificial.

---

## 🛠️ Tecnologias e Engenharia do Projeto

O projeto integra ferramentas de desenvolvimento web e processamento de linguagem natural, utilizando Python no back-end e tecnologias web na interface.

### 🖥️ Back-End e Inteligência Artificial

- **Python 3:** linguagem utilizada no desenvolvimento da aplicação.
- **Flask:** framework web responsável pelas rotas e pelo processamento das requisições.
- **Hugging Face Transformers:** biblioteca utilizada para executar o pipeline de análise de sentimentos (`sentiment-analysis`).
- **PyTorch:** biblioteca utilizada como mecanismo de execução de modelos de Inteligência Artificial.

### 🎨 Front-End e Interface

- **HTML5:** estrutura da interface apresentada ao usuário.
- **CSS3:** estilização visual e apresentação da aplicação.
- **Jinja2:** mecanismo de templates integrado ao Flask, responsável por apresentar dinamicamente os resultados enviados pelo Python.

---

## 📁 Estrutura de Pastas do Projeto

```text
analisador-de-sentimentos/
│
├── static/
│   └── style.css
│
├── templates/
│   └── index.html
│
├── venv/
│
├── .gitattributes
├── .gitignore
├── analisador.py
├── gunicornanalisador.py
├── README.md
└── requirements.txt
```

### Principais arquivos

- **analisador.py:** arquivo principal da aplicação, responsável pelas rotas, recebimento dos textos e execução da análise de sentimentos.
- **gunicornanalisador.py:** arquivo auxiliar com a importação da aplicação Flask para execução por meio de um servidor compatível.
- **requirements.txt:** lista das dependências Python necessárias ao projeto.
- **templates/index.html:** interface HTML da aplicação.
- **static/style.css:** arquivo responsável pela identidade visual e estilização da interface.
- **venv/:** ambiente virtual utilizado para isolar as dependências do projeto.

---

## ⚙️ Como Executar Localmente

Para executar o projeto em seu computador, siga os passos abaixo.

### 1. Clone o repositório

```bash
git clone https://github.com/atanpinho/analisador-de-sentimentos.git
```

### 2. Entre na pasta do projeto

```bash
cd analisador-de-sentimentos
```

### 3. Crie um ambiente virtual

```bash
python -m venv venv
```

### 4. Ative o ambiente virtual

No Windows:

```bash
.\venv\Scripts\activate
```

### 5. Instale as dependências

```bash
pip install -r requirements.txt
```

### 6. Execute a aplicação

```bash
python analisador.py
```

Acesse pelo navegador:

```text
http://127.0.0.1:5000
```

**Observação:** na primeira execução, o Transformers poderá precisar baixar os arquivos do modelo de análise de sentimentos. É necessário ter conexão com a internet.

---

## 📖 Sobre o E-book

Este projeto faz parte do ecossistema de aprendizado do e-book **"EU E IA — ANALISANDO E CONSTRUINDO PROJETOS"**.

A proposta da obra é demonstrar, na prática, como o estudo, a experimentação, a análise do código e a repetição consciente contribuem para a construção do domínio técnico.

Mais do que simplesmente utilizar ferramentas de Inteligência Artificial, o objetivo é compreender como elas funcionam e como podem ser integradas a soluções reais.
