# CDPeers — Dinâmica em Grupo

Repositório colaborativo para desenvolvimento das análises do case durante a dinâmica em grupo do CDPeers.

## Pré-requisitos

- Python 3.10 ou superior
- Visual Studio Code
- Extensões **Python** e **Jupyter** (Microsoft)

## Configuração do ambiente

1. Acesse o [repositório do projeto](https://github.com/dotlk/CDperrs_DinamicaEmGrupo_Orbit-shop).
2. Clique em **Code → Download ZIP**.
3. Extraia o arquivo ZIP em uma pasta de sua preferência.
4. Abra a pasta extraída no Visual Studio Code.

Crie um ambiente virtual pelo terminal integrado do VS Code (`Ctrl + '`):

```bash
python -m venv .venv
```

Ative o ambiente virtual:

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Executando os notebooks

1. Abra a pasta `notebooks/` no VS Code.
2. Abra o notebook `.ipynb` desejado.
3. No canto superior direito, selecione **Select Kernel**.
4. Escolha o ambiente virtual `.venv`.
5. Execute as células diretamente no VS Code.

## Estrutura do projeto

- `notebooks/`: notebooks individuais para as análises.
- `data/`: arquivos de dados utilizados no case.
- `database/`: arquivos relacionados ao banco de dados.
- `memo.md`: documento compartilhado para registrar resultados e conclusões.
- `requirements.txt`: dependências do projeto.

---

## Preparação do ambiente individual

Caso ainda não tenha o Python instalado, faça o download em [python.org](https://www.python.org/downloads/) e instale a versão 3.10 ou superior.

Verifique a instalação:

```bash
python --version
```

### 1. Crie sua pasta de trabalho

Crie uma pasta para organizar seus arquivos e entre nela:

```bash
mkdir CDPeers
cd CDPeers
```

Abra essa pasta no VS Code:

```bash
code .
```

Crie uma pasta para armazenar o banco de dados:

```bash
mkdir database
```

### 2. Instale as extensões necessárias

No VS Code, acesse a aba de extensões e instale:

- **Python** — Microsoft
- **Jupyter** — Microsoft

### 3. Configure o ambiente virtual

No terminal integrado do VS Code:

```bash
python -m venv .venv
```

Ative o ambiente virtual:

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Crie seu notebook

Na pasta de trabalho, crie um arquivo com a extensão `.ipynb`.

Exemplos:

- `questao1.ipynb`
- `questao2.ipynb`
- `questao3.ipynb`

Abra o notebook e selecione o ambiente virtual `.venv` como Kernel.

### 5. Comece a trabalhar!

Pronto! Seu ambiente está preparado.
Armazene o arquivo do banco de dados que seu grupo criará na pasta `database` 

Utilize seu notebook individual para desenvolver suas análises, consultas SQL, visualizações e conclusões.

