# Modelo de TCC em LaTeX (FAENG/UFMT)

Este repositório contém o modelo de TCC em LaTeX da Faculdade de Engenharia (FAENG/UFMT), baseado na classe `abntex2` e nas normas da ABNT.

## 1. Instalando o LaTeX

Para compilar o projeto no VS Code você precisa de uma distribuição LaTeX e de uma extensão para o editor.

### 1.1 Instalar uma distribuição LaTeX

Escolha **uma** das opções abaixo:

- **MiKTeX** (recomendado no Windows): <https://miktex.org/download>
- **TeX Live** (Windows/Linux/macOS): <https://www.tug.org/texlive/>

Durante a instalação, mantenha a opção de **instalar pacotes automaticamente sob demanda** habilitada (no MiKTeX: `Always install missing packages on-the-fly`). O projeto usa pacotes como `abntex2`, `acronym`, `booktabs`, `multirow`, `lipsum`, etc.

Após instalar, feche e reabra o terminal e confirme que os comandos funcionam:

```powershell
pdflatex --version
bibtex --version
latexmk --version
```

### 1.2 Instalar a extensão no VS Code

1. Abra o VS Code.
2. Vá em **Extensions** (`Ctrl+Shift+X`).
3. Procure por **LaTeX Workshop** (autor: James Yu) e clique em **Install**.

### 1.3 Compilar no VS Code

1. Abra a pasta do projeto no VS Code (`File > Open Folder...`).
2. Abra o arquivo `main.tex`.
3. Clique no ícone **TeX** na barra lateral e escolha **Build LaTeX project** (`Ctrl+Alt+B`).
4. O PDF gerado será `main.pdf`. Para visualizar, use **View LaTeX PDF** (`Ctrl+Alt+V`).

A extensão compila automaticamente ao salvar o arquivo. O projeto usa BibTeX para as referências, então a sequência completa de compilação é:

```
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

> **Dica:** se aparecerem erros de pacotes faltando, no MiKTeX eles são instalados automaticamente; no TeX Live, use `tlmgr install <pacote>`.

## 2. Estrutura do projeto

### Arquivos que você deve editar

- **`main.tex`** — Arquivo principal. Contém a configuração do documento, os dados da **capa** e da folha de rosto (título, autores, cidade, ano, orientador) e a inclusão dos demais arquivos. Edite aqui os **nomes** e os **dados da capa**.
- **`editavel.tex`** — Arquivo onde fica o conteúdo do trabalho. É aqui que você escreve e organiza as **seções e capítulos** (Introdução, Requisitos, Diagramas, Testes, etc.).
- **`abreviaturas.tex`** — Lista de abreviaturas e siglas usadas no texto. Adicione cada sigla com `\acro{SIGLA}{Significado}`.
- **`abntex2-modelo-references.bib`** — Banco de referências bibliográficas no formato BibTeX. Adicione aqui as referências citadas no trabalho.
- **`figs/`** — Pasta onde devem ser colocadas **todas as imagens** do trabalho.

### Arquivos que não devem ser alterados

A menos que você entenda de classes e pacotes LaTeX, **não edite**:

- **`faeng.cls`** — Definições e estrutura do modelo do TCC.
- **`acronym.sty`** — Estrutura das siglas e da lista de siglas.
- **`main.aux`, `main.bbl`, `main.log`, `main.toc`, `main.pdf`, etc.** — Arquivos gerados automaticamente pela compilação. Não os edite manualmente.

## 3. Como editar o documento

### 3.1 Dados da capa e nomes (`main.tex`)

No topo de `main.tex` estão os comandos que preenchem a capa e a folha de rosto:

```latex
\titulo{Take a BIT}{Title}                         % título em português e em inglês
\autor{Luciano Tadeu, Douglas, Rafael, Gustavo, Felipe}{Sobrenome, Nome}
\local{Várzea Grande}                              % cidade
\data{2026}                                        % ano de defesa
%\orientador{Nome completo do Orientador}
%\coorientador{Nome completo do coorientador}
```

- **Título:** substitua os dois argumentos de `\titulo` (português e inglês).
- **Autores:** substitua os nomes em `\autor`. O segundo argumento é o formato usado na bibliografia.
- **Cidade e ano:** edite `\local` e `\data`.
- **Orientador/coorientador:** remova o `%` do início da linha e preencha o nome.

O tipo de documento e o curso também são definidos no início de `main.tex`:

```latex
\documentclass[tcc/eca]{faeng}
```

- **Tipo:** `tcc` (TCC) ou `qualitcc` (qualificação).
- **Curso:** `eq` (Química), `em` (Minas), `ec` (Computação), `et` (Transportes), `eca` (Controle e Automação).

### 3.2 Conteúdo, seções e capítulos (`editavel.tex`)

Todo o texto do trabalho fica em `editavel.tex`. Use os comandos:

```latex
\chapter[Introdução]{Introdução}   % capítulo
\section{Contexto}                 % seção
\subsection{Detalhes}              % subseção
```

Para adicionar um novo capítulo, copie o padrão de um capítulo existente e altere o título. Para incluir outro arquivo `.tex` no documento, adicione em `main.tex`:

```latex
\include{nome-do-arquivo}
```

### 3.3 Imagens (`figs/`)

1. Coloque **todas** as imagens dentro da pasta `figs/`.
2. No texto, inclua a imagem referenciando o caminho a partir da pasta `figs`, por exemplo:

```latex
\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.8\textwidth]{figs/minha-imagem.png}
    \caption{Descrição da imagem.}
    \label{fig:minha-imagem}
\end{figure}
```

3. Para citar a figura no texto, use `\ref{fig:minha-imagem}`.

Formatos recomendados: `.pdf`, `.png` ou `.jpg`. Dê preferência a nomes de arquivo sem espaços e sem acentos.

### 3.4 Abreviaturas e siglas (`abreviaturas.tex`)

Adicione as siglas no arquivo `abreviaturas.tex`:

```latex
\acro{SIGLA}{Significado completo}
```

Para exibir a lista de siglas no documento, descomente no `main.tex`:

```latex
\listasiglas{abreviaturas}
```

No texto, use a sigla com `\ac{SIGLA}`.

### 3.5 Referências bibliográficas

Adicione as referências em `abntex2-modelo-references.bib` e cite no texto com `\cite{chave}`. Após adicionar referências, compile novamente executando a sequência completa (`pdflatex` → `bibtex` → `pdflatex` → `pdflatex`).

## 4. Problemas comuns

- **Pacote não encontrado:** instale-o pelo gerenciador do MiKTeX (ou `tlmgr install <pacote>` no TeX Live).
- **Referências ou sumário desatualizados:** compile mais de uma vez (ou use a sequência completa com `bibtex`).
- **PDF não atualiza:** verifique se o arquivo aberto no visualizador é o `main.pdf` gerado na raiz do projeto.
- **Acentuação estranha:** confirme que os arquivos estão salvos em **UTF-8**.
