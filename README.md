# 🎓 EduTrack

<p align="center">
  <img src="edutrack/web/assets/logo-et-lockup.svg" alt="Logo do EduTrack" width="320">
</p>

<p align="center"><b>Sistema web que compara o curso de Ciência da Computação com as vagas de tecnologia de Manaus/AM e recomenda uma trilha de disciplinas ao estudante.</b></p>

<p align="center"><i>Seu caminho entre a formação acadêmica e o mercado de trabalho.</i></p>

<p align="center">
  <a href="https://edutrack-gnn.onrender.com"><img src="https://img.shields.io/badge/site-no%20ar-46E3B7?logo=render&logoColor=white" alt="Site no ar"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/FastAPI-0.143-009688?logo=fastapi&logoColor=white" alt="FastAPI 0.143">
  <img src="https://img.shields.io/badge/unittest-95%20testes%20OK-brightgreen" alt="unittest: 95 testes OK">
  <img src="https://img.shields.io/badge/WCAG-2.1%20AA-blue" alt="WCAG 2.1 AA">
  <a href="https://github.com/LucasUch0/EduTrack-ET/stargazers"><img src="https://img.shields.io/github/stars/LucasUch0/EduTrack-ET?style=social" alt="Stars"></a>
  <a href="https://github.com/LucasUch0/EduTrack-ET/forks"><img src="https://img.shields.io/github/forks/LucasUch0/EduTrack-ET?style=social" alt="Forks"></a>
  <img src="https://img.shields.io/badge/PRs-bem--vindos-brightgreen" alt="PRs bem-vindos">
</p>

<p align="center">
  <a href="https://edutrack-gnn.onrender.com">Site ao vivo</a> ·
  <a href="https://edutrack-gnn.onrender.com/docs">API</a> ·
  <a href="https://github.com/LucasUch0/EduTrack-ET/issues/new?labels=bug">Reportar bug</a> ·
  <a href="https://github.com/LucasUch0/EduTrack-ET/issues/new?labels=enhancement">Sugerir melhoria</a>
</p>

<p align="center"><sub>O site usa o plano gratuito do Render: depois de 15 minutos sem uso, a primeira visita pode levar cerca de 1 minuto para abrir. Para usar sem esperar, rode no seu computador com o <code>iniciar.bat</code> (veja <a href="#-começando">Começando</a>).</sub></p>

## 📋 Sobre o Projeto

O que um curso ensina e o que as vagas de emprego pedem raramente são comparados de forma sistemática. Nos dados desta versão, as **65 vagas de TI de Manaus** pedem **69 competências**, e **37 delas não são ensinadas** em nenhuma disciplina do curso, que cobre **50% da demanda**. O estudante não sabe o que ainda falta para as vagas da sua cidade nem quais disciplinas o aproximam delas, e a coordenação não tem um retrato atualizado das lacunas da grade.

O **EduTrack** compara o Projeto Pedagógico de Curso de Ciência da Computação da FAMETRO (currículo **CCO-2024/1**) com os anúncios de vaga. Ele monta um **grafo de conhecimento** com disciplinas, competências e vagas, mostra ao estudante o que falta e recomenda uma **trilha de disciplinas** na ordem em que dá para cursá-las. Para a coordenação, aponta as competências pedidas pelo mercado que nenhuma disciplina ensina. O trabalho também compara uma rede neural de grafos (**GraphSAGE**) com uma linha de base textual (**TF-IDF**). O objetivo é aproximar a formação do mercado de trabalho, alinhado ao **ODS 4 (Meta 4.4)** da Agenda 2030.

É o Trabalho de Conclusão de Curso (TCC) de **Ciência da Computação** do **Centro Universitário FAMETRO** (2026).

## ✨ Principais Funcionalidades

- 📚 **Suas disciplinas (RF27)** - marcar o que já concluiu, com busca, atalho "Marcar tudo até o 3º período" e "Desfazer"; sem login nem cadastro
- 🔍 **O que falta (RF28)** - sua cobertura do mercado, as competências que faltam por prioridade (Alta, Média, Baixa) e a vaga mais compatível
- 🧭 **Sua trilha (RF29, RF30)** - as disciplinas que mais aumentam sua cobertura, na ordem dos pré-requisitos, com a cobertura de hoje, depois da trilha e o máximo com o curso todo
- 🎯 **Perfil de vaga (RF31)** - restringe a trilha a Desenvolvimento, Dados e IA, Infraestrutura, Automação Industrial ou Sistemas Corporativos
- 💾 **Salvar e continuar (RF31a)** - a trilha sai em CSV ou JSON, e a seleção vai para um arquivo que você abre quando voltar
- 📈 **Mercado** - as vagas de TI de Manaus com busca, filtros por área e nível e quantos requisitos de cada vaga você já tem
- 🏫 **Coordenação (RF32–RF35)** - competências pedidas e não ensinadas, cobertura por categoria e diagnóstico em CSV para o NDE
- 🕸 **Ver a rede (RF22)** - o grafo das disciplinas e das competências mais pedidas, com as sugestões da GNN e uma tabela equivalente
- 🤖 **Dois métodos de IA (RF26, RF36–RF39)** - GraphSAGE e TF-IDF avaliados nas mesmas partições, com Precision@k, Recall@k e AUC
- 📶 **Funciona sem internet** - no computador, a página não carrega nada de fora: fontes, scripts e dados vêm do próprio serviço

## 📐 Requisitos e regras de negócio

| Requisito | Onde está |
|---|---|
| **RF01–RF06** Coleta de vagas de Manaus (robots.txt, intervalo, deduplicação, log) | `edutrack/collect/scrape_talent.py` |
| **RF07–RF10a** Extração das disciplinas do PPC | `edutrack/parse/parse_ppc.py` |
| **RF11–RF16** Ontologia e normalização de competências em duas camadas | `edutrack/normalize/`, `GET /api/normalizar`, `GET /api/ontologia` |
| **RF17–RF22** Grafo heterogêneo (Disciplina, Competência, Vaga) | `edutrack/graph/hetero.py`, aba *Sobre → Ver a rede*, `GET /api/grafo/subgrafo` |
| **RF23–RF26** Modelo GraphSAGE e afinidade disciplina–competência | `edutrack/model/`, `GET /api/afinidade` |
| **RF27–RF31a** Trilha do estudante e cobertura antes e depois | aba *Minha trilha*, `POST /api/trilha` |
| **RF32–RF35** Diagnóstico curricular para a coordenação | aba *Coordenação*, `GET /api/diagnostico`, `GET /api/diagnostico.csv` |
| **RF36–RF40** Avaliação (P@k, R@k, AUC, tempos, reprodutibilidade) | `edutrack/model/evaluate.py`, `GET /api/metricas` |
| **RF41–RF44** Privacidade, origem dos dados e energia | `docs/DATA_SOURCES.md`, aba *Sobre*, `GET /api/sobre` |

Regras de negócio (numeração igual ao Documento de Requisitos v1.1):

- **RN01 – Só competências canônicas:** só as competências da ontologia viram nós do grafo; termos não resolvidos ficam em quarentena.
- **RN02 – Limiar da camada aproximada:** a normalização aproximada só aceita termos com escore de pelo menos **0,87** (ajustável em `config.yaml`).
- **RN03 – Pré-requisitos:** a trilha nunca põe uma disciplina antes dos seus pré-requisitos nem repete uma já cursada.
- **RN04 – Só vagas de Manaus:** vagas de outras cidades são descartadas na coleta.
- **RN05 – Tamanho da trilha:** 5 disciplinas por padrão (pode ser 1, 3, 5 ou 10 na página e de 1 a 10 na API).
- **RN06 – Grade completa no grafo:** toda disciplina identificada da grade vira nó do grafo.
- **RN07 – Nada é guardado:** a seleção do estudante é usada em memória e descartada; uma sessão nova começa vazia.
- **RN08 – Sem autenticação:** não há login, conta nem token.

| RNF | Como foi atendido |
|---|---|
| **RNF01–RNF03** Desempenho em computador comum | Avaliação completa em 98 s numa CPU de 2 núcleos, sem GPU; resposta da API em 10 ms (p95); pico de 165 MB de memória |
| **RNF07** Cache do pipeline | Impressão digital SHA-256 das entradas de cada etapa, igual no Windows e no Linux: a 2ª execução leva 0,16 s contra 105 s |
| **RNF09–RNF13** Acessibilidade | WCAG 2.1 AA, auditado nas 8 abas e nos 2 temas (ver [Acessibilidade](#-acessibilidade-e-usabilidade)) |
| **RNF14–RNF17** LGPD | Base legal, robots.txt, retenção e minimização documentados (ver [Segurança e LGPD](#-segurança-e-lgpd)) |
| **RNF18** Cobertura da normalização | 85,1% dos termos técnicos das vagas reconhecidos (meta: 85%) |
| **RNF23, RNF29** Dependências | Versões exatas (`==`) em `requirements.txt` |
| **RNF25, RNF26** Reprodutibilidade | Limiares, caminhos e sementes em `config.yaml`; o pipeline refeito do zero reproduz as mesmas métricas |
| **RNF28** Custo zero | Sem serviço pago nem banco de dados; roda num computador comum |

Situação de cada um dos 86 itens (46 RF, 32 RNF e 8 RN): [`docs/RELATORIO_TESTES.md`](docs/RELATORIO_TESTES.md).

## 🔒 Segurança e LGPD

- **Sem login, cadastro ou banco de dados.** A API só lê arquivos já processados e não tem nenhuma rota que grave dados.
- A lista de disciplinas marcadas chega no corpo da requisição, é usada em memória e **descartada**; a resposta vem com `Cache-Control: no-store`.
- No navegador, a seleção fica no `sessionStorage` (apagado ao fechar a aba); o `localStorage` guarda só a preferência de tema e de movimento. **Sem cookies.**
- **Política de segurança de conteúdo (CSP)** que só aceita o próprio servidor, além de `X-Content-Type-Options: nosniff` e `Referrer-Policy: no-referrer`.
- Entradas validadas pelo Pydantic (até 60 disciplinas, trilha de 1 a 10, perfis e modelos de uma lista fechada); entrada inválida recebe `422` com o motivo.
- Os anúncios de vaga tiveram **e-mails, telefones e links removidos** na coleta; o sistema não trata dados de candidatos.
- A coleta respeitou o `robots.txt` do portal, com 1,5 s entre requisições, teto de requisições e User-Agent que identifica o projeto.
- Nenhum segredo no código e nenhuma variável secreta na publicação.

O tratamento de dados segue a **Lei nº 13.709/2018 (LGPD)**. Origem, base legal e prazo de retenção de cada conjunto: [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md).

## ♿ Acessibilidade e usabilidade

Identidade visual em **azul-escuro**: tema escuro por padrão e tema claro, azul-céu nas ações, âmbar para o que você tem hoje, verde-menta para o que a trilha acrescenta e rosa para as lacunas. O logo é o monograma **ET** num bloco azul, com as fontes Inter e JetBrains Mono servidas pelo próprio projeto.

- Contraste conferido em todo texto visível nos dois temas: o menor é **4,65:1**; bordas de campo com pelo menos 3:1 e anel de foco a **5,07:1** (escuro) e **6,21:1** (claro).
- **Cor nunca sozinha:** competência sem disciplina aparece em losango, sugestão da GNN em linha tracejada e a prioridade vem escrita.
- Navegação completa **por teclado**, link **"Pular para o conteúdo"**, diálogos que prendem o foco, fecham com Esc e devolvem o foco ao botão de origem.
- O grafo tem **tabela equivalente** para leitor de tela, e a trilha também é descrita em texto.
- Sem rolagem lateral em **320 px** e sem perda de conteúdo com zoom de **200%**; o tema segue o sistema e o botão ⏸ reduz as animações.

| Heurística de Nielsen | Exemplos no sistema |
|---|---|
| 1. Visibilidade do status | Indicador de etapas 1 · 2 · 3; contador de disciplinas marcadas; a trilha recalcula na hora e avisa quando você troca uma opção |
| 2. Linguagem do usuário | "O que falta aprender", "Sua cobertura do mercado", "Quero trabalhar com", prioridade Alta, Média ou Baixa |
| 3. Controle e liberdade | "Desfazer" depois de "Limpar" e de "Marcar tudo até o período"; o botão Voltar do navegador funciona entre as abas |
| 4. Consistência | O nome de uma competência ou disciplina abre o mesmo detalhe em qualquer tela; os mesmos painéis e selos em todas as abas |
| 5. Prevenção de erros | "Ver o que falta" só libera com uma disciplina marcada; etapas 2 e 3 travadas até a anterior; confirmação antes de substituir a seleção por um arquivo |
| 6. Reconhecimento | Disciplinas pelo nome, agrupadas por período, sem códigos; o pré-requisito aparece ao lado |
| 7. Flexibilidade | Atalho "Marcar tudo até o período"; menu no topo (computador) e gaveta (celular); "Ajustes" com o método de IA e o tamanho da trilha |
| 8. Design minimalista | Painéis que se recolhem; explicações técnicas só quando você pede |
| 9. Mensagens de erro | "Arquivo não reconhecido: escolha um arquivo .json gerado em Salvar arquivo"; "Não foi possível carregar os dados" com "Tentar de novo" |
| 10. Ajuda | "Como ler estes números", aba Sobre com "Como funciona" e documentação da API em `/docs` |

## ⚠️ Limitações conhecidas

- 7 das 39 disciplinas da grade ainda não constam das fontes desta versão, e 14 usam ementa de referência redigida pelos autores.
- As vagas vêm de **um único portal e de um único dia** (08/10/2026): a demanda é um retrato, não uma série histórica.
- A ontologia e os pré-requisitos foram curados pelos autores e precisam de validação da coordenação.
- As ligações disciplina–competência saem do texto das ementas: o que não está escrito não é contado.
- As disciplinas de apoio sugeridas pela GNN e a usabilidade da interface ainda não foram avaliadas com pessoas.
- No plano gratuito do Render, o site "dorme" após 15 minutos sem uso; a documentação da API em `/docs` precisa de internet.
- O EduTrack dá uma **sugestão estatística**, não orientação profissional. Protótipo acadêmico, ainda não adotado oficialmente pela FAMETRO.

## 🎬 Demonstração

### Screenshots

**[Tela Inicial]**

![Tela inicial](docs/screenshots/01-inicio.png)

**[Suas disciplinas]**

![Suas disciplinas](docs/screenshots/02-suas-disciplinas.png)

**[O que falta]**

![O que falta](docs/screenshots/03-o-que-falta.png)

**[Sua trilha]**

![Sua trilha](docs/screenshots/04-sua-trilha.png)

**[Cursar nesta ordem]**

![Ordem da trilha](docs/screenshots/05-trilha-ordem.png)

**[Mercado]**

![Mercado de TI em Manaus](docs/screenshots/06-mercado.png)

**[Detalhe de uma competência]**

![Detalhe de uma competência](docs/screenshots/10-detalhe.png)

**[Coordenação]**

![Lacunas do curso](docs/screenshots/07-coordenacao.png)

**[Sobre]**

![Sobre o EduTrack](docs/screenshots/08-sobre.png)

**[Ver a rede]**

![Grafo de disciplinas e competências](docs/screenshots/09-rede.png)

**[Tema claro]**

![Tema claro](docs/screenshots/11-tema-claro.png)

**[Versão para celular]**

<p align="center">
  <img src="docs/screenshots/12-celular-inicio.png" alt="Início no celular" width="260">
  <img src="docs/screenshots/13-celular-menu.png" alt="Menu no celular" width="260">
  <img src="docs/screenshots/14-celular-trilha.png" alt="Trilha no celular" width="260">
</p>

### Fluxo principal

Início → Suas disciplinas → O que falta → Sua trilha:

![Fluxo principal](docs/screenshots/fluxo-principal.gif)

## 📊 Resultados (coleta de 08/10/2026)

- **32 de 39** disciplinas do PPC e **65 vagas** de TI de Manaus.
- O curso cobre **50%** da demanda das vagas; 37 das 69 competências pedidas não são ensinadas.
- Avaliação em **20 sementes** (partição 70/10/20). No cenário com texto mascarado, o TF-IDF acertou mais que a GNN (Recall@5 de **0,71** contra **0,52**), então a aplicação usa o TF-IDF por padrão. A GNN supera as referências simples e sugere disciplinas de apoio para competências que nenhuma ementa cita.

| Modelo (texto mascarado) | P@5 | R@5 | AUC |
|---|---|---|---|
| TF-IDF (cosseno) | 0,165 | 0,706 | 0,844 |
| GraphSAGE + texto (híbrido) | 0,124 | 0,518 | 0,763 |
| GraphSAGE (GNN) | 0,125 | 0,527 | 0,769 |
| Coocorrência (heurística) | 0,093 | 0,424 | 0,612 |
| Popularidade | 0,057 | 0,239 | 0,505 |

Tabela completa, com desvio padrão e os dois cenários: [`artifacts/metrics/tabela_comparativa.csv`](artifacts/metrics/tabela_comparativa.csv).

## 🛠 Tecnologias Utilizadas

### Frontend

- ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
- ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
- ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) (ES6+ em módulos, Fetch API, sem frameworks)
- ![Inter](https://img.shields.io/badge/Inter_+_JetBrains_Mono-333333?style=for-the-badge) (fontes servidas pelo próprio projeto)

### Backend

- ![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
- ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) (com `uvicorn` e `pydantic`)
- ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) (grafo heterogêneo e GraphSAGE implementados em NumPy)

### Pipeline de dados e modelo

- ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) (TF-IDF e SVD)
- ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
- ![pdfplumber](https://img.shields.io/badge/pdfplumber-555555?style=for-the-badge) (extração do PPC)
- ![Requests](https://img.shields.io/badge/Requests-2B5B84?style=for-the-badge) + ![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-43B02A?style=for-the-badge) (coleta de vagas)
- ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge) (figuras do artigo)

### Ferramentas

- ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
- ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
- ![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
- ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white) (auditoria de acessibilidade e screenshots)
- ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

### Arquitetura

```
Navegador (celular ou computador)
    │  HTML, CSS e JavaScript — servidos pela própria API
    │  Fetch API (sem login, sem cookies)
    ▼
API REST — Python + FastAPI — no seu computador ou no Render
    ├── Rotas (/api/...) só de leitura, exceto POST /api/trilha (calcula e descarta)
    ├── Recomendação: trilha, cobertura e diagnóstico (edutrack/recommend)
    └── Modelo: afinidade TF-IDF e GraphSAGE (edutrack/model)
    ▼
Arquivos versionados no repositório (sem banco de dados)
    ├── artifacts/graph  — grafo de conhecimento
    ├── artifacts/model  — modelo treinado e matrizes de afinidade
    └── data/processed   — disciplinas, competências e vagas

Pipeline (offline):  PPC + vagas ─► extração ─► normalização ─► grafo ─► treino e avaliação ─► artifacts/
```

## 🚀 Começando

### 📦 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Python](https://www.python.org/downloads/) 3.10 ou mais novo (testado no 3.12 e no 3.13). No Windows, marque **"Add python.exe to PATH"** na instalação
- [Git](https://git-scm.com/)
- [VS Code](https://code.visualstudio.com/) (opcional, para editar o código)

Não é preciso banco de dados, GPU nem conta em nenhum serviço.

### 💻 Instalação

1. **Clone o repositório**

   ```
   git clone https://github.com/LucasUch0/EduTrack-ET.git
   ```

2. **Acesse a pasta do projeto**

   ```
   cd EduTrack-ET
   ```

3. **Abra a aplicação com dois cliques**

   - **Windows:** dê dois cliques em `iniciar.bat`
   - **Linux/macOS:** `./iniciar.sh`

   O script procura o Python, cria o ambiente em `~/.edutrack-gnn`, instala as dependências na primeira vez e abre o navegador quando o serviço responder. Opções: `--porta 8123`, `--reinstalar`, `--sem-navegador`.

4. **Ou instale as dependências manualmente**

   ```
   python -m pip install -r requirements.txt
   ```

5. **E execute a API**

   ```
   python -m uvicorn edutrack.api.main:app --port 8000
   ```

6. **Abra no navegador**

   ```
   http://127.0.0.1:8000
   ```

   A documentação interativa da API fica em `http://127.0.0.1:8000/docs`.

O grafo e o modelo já treinados acompanham o projeto: **nada precisa ser treinado para usar**.

7. **(Opcional) Refaça o pipeline**

   Para refazer a extração, a normalização, o grafo, o treino e a avaliação a partir dos dados brutos:

   ```
   python -m pip install -r requirements-pipeline.txt
   python scripts/run_pipeline.py              # PPC → normalização → avaliação → modelo final (~2,5 min)
   ```

   Todos os parâmetros (limiares, sementes, hiperparâmetros, termos de busca) ficam em [`config.yaml`](config.yaml). Etapas cujas entradas não mudaram são reaproveitadas do cache; `--forcar` refaz tudo.

## ☁️ Publicação (deploy)

| Parte | Serviço | Como atualiza |
|---|---|---|
| Página + API | Render (plano gratuito) | Sozinho, a cada push na `main` (`autoDeploy` no `render.yaml`) |
| Grafo e modelo | Versionados em `artifacts/` | Rodar o pipeline localmente e fazer commit dos arquivos gerados |

No Render: **New → Blueprint** e escolha este repositório. O [`render.yaml`](render.yaml) instala só as dependências da aplicação e verifica a saúde do serviço em `/api/saude`. Variável no Render: `PYTHON_VERSION=3.12.10` (já definida no `render.yaml`). Não há variáveis secretas.

## 📖 Como Usar

### Exemplo Básico

O caminho do estudante no site:

```
Início ─► Suas disciplinas ─► O que falta ─► Sua trilha (5 disciplinas, RN05)
                                                  │
                    Quero trabalhar com (perfil) ◄┘
                    ├── ordem que respeita os pré-requisitos (RN03)
                    ├── cobertura de hoje → depois da trilha → máximo com o curso todo
                    └── baixar em CSV ou JSON

Coordenação ─► competências pedidas e não ensinadas ─► Baixar CSV para o NDE
```

Para testar sem pensar em quais disciplinas marcar, use o atalho **"Marcar tudo até o"** na etapa *Suas disciplinas*:

| Situação | Marcar tudo até o | Quero trabalhar com | Resultado da trilha de 5 disciplinas |
|---|---|---|---|
| Estudante entrando no 4º período | 3º período (14 disciplinas) | Todas as vagas (65) | cobertura de 14% para 42%, começando por Redes de Computadores |
| O mesmo estudante, de olho em dados | 3º período (14 disciplinas) | Dados e Inteligência Artificial (6 vagas) | de 14% para 42%, começando por Modelagem e Projetos de Bancos de Dados |
| Estudante entrando no 6º período | 5º período (21 disciplinas) | Desenvolvimento de Software (24 vagas) | de 44% para 52% |

### Exemplo Avançado

Usando a API direto com `fetch`: disciplinas, trilha e diagnóstico.

```js
const API = "http://127.0.0.1:8000/api";

// 1. Disciplinas do PPC: os ids servem de entrada para a trilha
const { disciplinas } = await fetch(`${API}/disciplinas`).then((r) => r.json());

// 2. Trilha: a seleção é usada em memória e descartada (RN07)
const resposta = await fetch(`${API}/trilha`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    cursadas: ["aed1", "aed2", "programacao_oo", "sistemas_operacionais"],
    perfil: "dados_ia",   // opcional: todos, desenvolvimento, dados_ia, infraestrutura, industria, corporativo
    k: 5,                 // RN05: padrão 5, de 1 a 10
    modelo: "auto"        // auto, tfidf ou gnn
  })
});

if (resposta.status === 422) console.log("Entrada inválida: confira os ids, o perfil e o k.");
if (resposta.ok) {
  const t = await resposta.json();
  console.log(`Cobertura: ${t.aderencia_antes} → ${t.aderencia_depois}`);
  t.trilha.forEach((d) => console.log(d.ordem, d.nome, d.motivo));
}

// 3. Diagnóstico da coordenação em CSV
const csv = await fetch(`${API}/diagnostico.csv?perfil=todos`).then((r) => r.text());
```

Todas as rotas ficam em `/api`. Nenhuma exige autenticação (RN08).

| Método | Rota | Quem |
|---|---|---|
| `GET` | `/api/saude` | pública (verificação de funcionamento) |
| `GET` | `/api/disciplinas` | pública (disciplinas do PPC com período, fonte da ementa e competências) |
| `GET` | `/api/habilidades` · `/api/ontologia` | pública (competências e ontologia controlada) |
| `GET` | `/api/perfis` | pública (perfis de vaga) |
| `GET` | `/api/mercado` | pública (competências mais pedidas) |
| `POST` | `/api/trilha` | pública (trilha e cobertura antes e depois; nada é gravado) |
| `GET` | `/api/afinidade` | pública (disciplinas por afinidade com competências) |
| `GET` | `/api/diagnostico` · `/api/diagnostico.csv` | pública (lacunas do curso para a coordenação) |
| `GET` | `/api/metricas` | pública (Precision@k, Recall@k, AUC, tempos e energia) |
| `GET` | `/api/grafo/subgrafo` | pública (vizinhança de uma disciplina ou competência) |
| `GET` | `/api/normalizar` · `/api/normalizacao/auditoria` | pública (normalização de um termo e trilha de auditoria) |
| `GET` | `/api/interface` | pública (pacote de leitura usado pela página) |
| `GET` | `/api/sobre` | pública (origem dos dados, cobertura e governança) |

Parâmetros, corpos e códigos de resposta de cada rota: `/docs` (Swagger UI) com a aplicação rodando, ou [no site publicado](https://edutrack-gnn.onrender.com/docs).

## 🗂 Estrutura de Pastas

```
📦 EduTrack-ET
├── 📁 edutrack/                      # Código da aplicação e do pipeline
│   ├── 📁 collect/                   # Coleta de vagas (robots.txt, intervalo, limpeza)
│   ├── 📁 parse/                     # Extração das disciplinas do PPC
│   ├── 📁 normalize/                 # Normalização das competências (exata + aproximada)
│   ├── 📁 graph/                     # Grafo heterogêneo
│   ├── 📁 model/                     # GraphSAGE, linhas de base, avaliação e treino final
│   ├── 📁 recommend/                 # Trilha, cobertura e diagnóstico
│   ├── 📁 green/                     # Medição de energia e CO₂
│   ├── 📁 api/                       # Serviço FastAPI (main.py) e esquemas de entrada e saída
│   └── 📁 web/                       # Página publicada
│       ├── 📄 index.html             # Todas as abas (Início, Minha trilha, Mercado, Coordenação, Sobre)
│       ├── 📁 css/                   # style.css (base e temas) e components.css
│       ├── 📁 js/                    # app.js (início), um módulo por aba, dados.js (rede)
│       ├── 📁 fonts/                 # Inter e JetBrains Mono
│       └── 📁 assets/                # Logo
├── 📁 data/
│   ├── 📁 raw/                       # PPC (PDF), grade, ementas de referência, pré-requisitos, vagas
│   ├── 📁 processed/                 # Disciplinas, competências e vagas processadas
│   └── 📁 ontology/                  # Vocabulário controlado de competências
├── 📁 artifacts/                     # Grafo, modelo treinado, métricas e cache do pipeline
├── 📁 scripts/
│   ├── 📄 run_pipeline.py            # Pipeline completo, com cache por etapa
│   ├── 📄 auditoria_interface.py     # Auditoria de acessibilidade (Chromium)
│   ├── 📄 coleta_navegador.js        # Coleta usada nesta versão dos dados
│   └── 📄 ...                        # Figuras, latência, ajuste de hiperparâmetros
├── 📁 tests/                         # Testes automatizados (unittest)
├── 📁 docs/
│   ├── 📁 screenshots/               # Telas usadas neste README
│   ├── 📁 figuras/                   # Figuras do artigo
│   ├── 📄 DATA_SOURCES.md            # Origem, base legal e retenção dos dados
│   ├── 📄 RELATORIO_TESTES.md        # Situação de cada requisito
│   └── 📄 COMPLEXIDADE.md · VALIDACAO_FUZZY.md
├── 📄 config.yaml                    # Todos os parâmetros do pipeline
├── 📄 iniciar.bat · iniciar.sh · iniciar.py   # Abrem a aplicação com dois cliques
├── 📄 render.yaml                    # Publicação no Render
├── 📄 requirements.txt               # Dependências da aplicação
├── 📄 requirements-pipeline.txt      # Dependências do pipeline e dos testes
└── 📄 README.md
```

## 🧪 Testes

Instale as dependências do pipeline e rode os testes na raiz do projeto:

```
# Windows (PowerShell)
python -m pip install -r requirements-pipeline.txt
python -m unittest discover -s tests -t .
```

```
# Linux/macOS
python3 -m pip install -r requirements-pipeline.txt
python3 -m unittest discover -s tests -t .
```

| Arquivo | O que confere |
|---|---|
| `test_requisitos.py` | 57 testes com o ID do requisito no nome (ex.: `test_RF29_RN03_...`): coleta, extração, normalização, grafo, avaliação, recomendação, privacidade e cache |
| `test_api.py` | Rotas de leitura, validação de entrada, CSV, nenhuma rota de escrita e nenhuma requisição a terceiros |
| `test_coleta.py` | Leitura dos anúncios, remoção de dados pessoais, duplicatas e funções não técnicas |
| `test_normalizacao.py` | Sinônimos, camada aproximada (variações aceitas, falsos positivos rejeitados), auditoria e extração do PPC |
| `test_recomendacao.py` | Pré-requisitos, nada já cursado, cobertura crescente, perfis e diagnóstico |
| `test_sage.py` | GraphSAGE: gradiente conferido por diferenças finitas, treino reprodutível e AUC |

Última execução registrada: **95 testes OK** (29/11/2026, Windows, Python 3.12), sendo 1 falha esperada e marcada (energia da coleta, RF44). A recomendação também foi conferida em 400 seleções aleatórias × 6 perfis × k de 1 a 10 × 2 modelos, sem nenhuma violação de pré-requisito.

A acessibilidade é auditada no navegador, com a aplicação rodando:

```
python scripts/auditoria_interface.py http://127.0.0.1:8000/
```

Requer o Playwright com o Chromium (`pip install playwright` e `playwright install chromium`). Detalhes, problemas encontrados e correções: [`docs/RELATORIO_TESTES.md`](docs/RELATORIO_TESTES.md).

## 🤝 Contribuindo

O projeto é desenvolvido em dupla. Para propor uma mudança:

1. Atualize sua cópia (`git pull`)
2. Crie uma branch (`git checkout -b feature/minha-mudanca`)
3. Rode os testes (`python -m unittest discover -s tests -t .`) e confira a página em 320, 390, 768 e 1024 px, nos temas claro e escuro
4. Faça commit com uma mensagem que diga o que mudou (`git commit -m "Corrige ..."`)
5. Envie a branch (`git push origin feature/minha-mudanca`) e abra um Pull Request

Se mudar um parâmetro do pipeline, rode `python scripts/run_pipeline.py` e faça commit dos arquivos gerados.

## 👥 Autores

| Nome | Papel |
|---|---|
| Lucas Uchoa Rebouças | Autor |
| Alexandre Marinho Barroso | Autor |
| Profa. MBA Luana Leal | Orientadora |

Centro Universitário FAMETRO · Ciência da Computação · Manaus/AM, 2026.
