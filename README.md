# Segundo Cérebro com IA — Automação de Dados com Python

Projeto do desafio **Afya — Automação de Dados com IA**, da DIO, desenvolvido com o Gemini Notebook (NotebookLM).

## Tema e objetivo

**Tema:** Automação de dados com Python e inteligência artificial.

**Objetivo:** Construir um assistente de estudo que explique como extrair, transformar, validar e carregar dados, orquestrar tarefas recorrentes e preparar pipelines confiáveis de machine learning, fundamentando suas respostas em fontes selecionadas.

🔗 [Acessar o notebook compartilhado](https://notebook.google.com/notebook/1732a4b1-d637-4446-a4b6-577bc386a959) — qualquer pessoa com o link pode visualizar.

## Seleção das fontes

Os critérios adotados foram: autoria identificável, relação direta com o tema, acesso público, preferência por fontes primárias e documentação técnica oficial, complementaridade e aplicabilidade prática. Foram selecionados seis materiais em três formatos (páginas de documentação, vídeo e artigo científico em PDF).

| ID | Fonte | Formato | Por que foi escolhida |
|---|---|---|---|
| F1 | [Google Cloud — O que é ETL?](https://cloud.google.com/learn/what-is-etl?hl=pt-BR) | Artigo técnico | Explica a definição de ETL, suas etapas e a relação entre integração e qualidade dos dados. |
| F2 | [pandas — Getting started](https://pandas.pydata.org/docs/getting_started/index.html) | Documentação | Fonte oficial da biblioteca para leitura, escrita, seleção, transformação e análise de dados tabulares. |
| F3 | [scikit-learn — Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) | Documentação | Fonte oficial para compreender erros comuns de pré-processamento, avaliação e data leakage. |
| F4 | [Apache Airflow — What is Airflow?](https://airflow.apache.org/docs/apache-airflow/stable/index.html) | Documentação | Fonte oficial sobre orquestração de workflows em Python, DAGs, agendamento e monitoramento. |
| F5 | [freeCodeCamp.org — Pandas & Python for Data Analysis by Example](https://www.youtube.com/watch?v=gtjxAH8uaP0) | Vídeo | Curso público com exemplos de DataFrames, filtragem, limpeza, junções e agrupamentos. Complementa a documentação com prática. |
| F6 | [Breck et al. (2019) — Data Validation for Machine Learning](https://proceedings.mlsys.org/paper_files/paper/2019/file/928f1160e52192e3e0017fb63ab65391-Paper.pdf) | Artigo científico (PDF) | Trabalho publicado nos anais da conferência MLSys, com experiência de validação de dados em pipelines de ML em produção. |

### Deep Research

Consulta realizada: "Busque fontes oficiais, abertas e confiáveis sobre automação de dados com Python e machine learning: preparação e validação de dados, ETL, pipelines, qualidade de dados e prevenção de vazamento de dados. Priorize documentação de projetos open source e instituições acadêmicas; inclua se possível um PDF técnico público. Evite blogs comerciais genéricos e conteúdos sem autoria."

A pesquisa retornou 42 fontes. Foi conferido o artigo Data Validation for Machine Learning na página oficial do evento, incluindo seu resumo e a disponibilidade do PDF. A importação da página de resultados apresentou erro; por isso, o PDF completo foi inserido diretamente e a fonte com falha removida. As demais sugestões não foram importadas automaticamente, evitando duplicidades e fontes menos pertinentes.

## Diretriz personalizada do notebook

> Comporte-se como um especialista didático em automação de dados com Python e inteligência artificial. Explique ETL, pandas, qualidade de dados, orquestração e pipelines de machine learning com exemplos práticos, em português brasileiro, conectando teoria e aplicação. Baseie todas as afirmações nas fontes selecionadas e cite a evidência correspondente em cada resposta. Diferencie fatos, recomendações e exemplos hipotéticos. Se as fontes não sustentarem uma informação, diga explicitamente que não encontrou evidência suficiente; não invente referências. Ao responder, organize a informação em passos ou tópicos claros quando útil e destaque limitações e boas práticas.

## Testes com perguntas e respostas

As sínteses abaixo são paráfrases das respostas efetivamente obtidas no Gemini Notebook em 21/12/2026. As referências F1–F6 correspondem à tabela anterior. Os números das citações no chat são específicos de cada resposta.

### 1. O que é ETL e como o pandas pode apoiar suas três etapas?

**Resposta sintetizada:** ETL integra dados por meio de extração das origens, transformação para limpeza e padronização e carregamento no destino. O pandas permite ler arquivos ou tabelas, filtrar registros, criar colunas e gravar os dados tratados. No exemplo hipotético, o notebook demonstrou a leitura de vendas em CSV, a seleção de quantidades positivas, o cálculo da receita e a exportação para outro CSV. Não foram apresentados limites numéricos de memória do pandas, pois as fontes não os sustentavam.

**Fontes citadas:** F1 (citações 1–6 e 15), F2 (7, 10, 11 e 13), F5 (8, 9, 12 e 14). A definição de ETL foi conferida na citação 1 da documentação do Google Cloud.

### 2. O que é data leakage e como os pipelines do scikit-learn ajudam a evitá-lo?

**Resposta sintetizada:** O vazamento ocorre quando informações indisponíveis no momento da previsão entram indevidamente no treinamento. Isso pode inflar as métricas durante a avaliação e reduzir a capacidade de generalização. O notebook recomendou separar treino e teste antes de ajustar transformadores e usar um Pipeline para aplicar o pré-processamento de forma consistente. O exemplo hipotético mostrou o erro de normalizar todo o conjunto antes da divisão, em vez de ajustar a normalização somente no treino.

**Fonte citada:** F3 (citações 1–4). A citação 1 abriu a seção 12.2, Data leakage, confirmando a definição e o problema de misturar treino e teste.

### 3. Como o Apache Airflow automatiza um fluxo ETL recorrente?

**Resposta sintetizada:** O Airflow representa o fluxo como um DAG que organiza tarefas, condições, dependências e agendamento. As tarefas podem ser definidas em Python e acompanhadas pela interface web, incluindo estado e logs. Como exemplo hipotético, um fluxo diário de vendas encadeia extrair, transformar e carregar; em caso de falha, os logs auxiliam a investigação e a tarefa pode ser reexecutada.

**Fonte citada:** F4 (citações 1–5), documentação oficial do Airflow, que foi aberta para verificar a função da ferramenta.

### 4. Por que a validação automatizada é importante em pipelines de IA?

**Resposta sintetizada:** Segundo o artigo de Breck et al., problemas nos dados de entrada podem comprometer os resultados de modelos, inclusive quando algoritmos e infraestrutura são eficientes. A validação antecipada reduz a propagação de falhas. O estudo descreve um sistema utilizado no TFX, verificações de esquema, monitoramento das diferenças entre os dados de treinamento e de produção e técnicas de teste. A resposta diferenciou a evidência do artigo de recomendações de uso.

**Fonte citada:** F6 (citações 1–6 e 10). O trecho do PDF foi aberto na interface para conferir o vínculo com o artigo científico.

## Materiais de estudo

- [Mapa mental interativo — visão integrada de automação de dados](https://notebook.google.com/notebook/1732a4b1-d637-4446-a4b6-577bc386a959/artifact/c1a239c3-2676-414f-ad22-e93420c0e4fc): relaciona ETL/ELT, pandas, Airflow e scikit-learn.
- [Apresentação completa — Pipelines Robustos de Dados e ML (11 slides)](https://notebook.google.com/notebook/1732a4b1-d637-4446-a4b6-577bc386a959/artifact/3fd45740-71c9-4b15-b71a-aea2d9b43f7a): revisa o mesmo tema em sequência didática. Ambos os materiais foram gerados com as cinco fontes originais, antes da inclusão do PDF complementar.

### Mapa mental expandido

![Mapa mental expandido](mapa_mental_captura.png)

**Arquivos disponíveis no repositório:**

- [Apresentação em PDF — arquivo original exportado pelo Gemini Notebook](Pipelines_Robustos_de_Dados_e_ML.pdf).
- [Mapa mental em PNG — captura do mapa expandido](mapa_mental_captura.png). A exportação nativa do mapa não pôde ser confirmada; por isso, foi usada uma captura real do artefato interativo, convertida para PNG sem alterar seu conteúdo.
- Os prints das citações estão incorporados à seção de evidências deste README.

## Reflexão sobre o aprendizado

O notebook demonstra que a IA pode organizar conteúdos técnicos e produzir explicações conectadas à evidência, mas a qualidade da seleção das fontes e a conferência das citações continuam indispensáveis. O projeto também mostra por que separar treinamento e teste, validar dados e monitorar pipelines são etapas importantes em uma automação confiável.

Nenhum conjunto de dados privado foi utilizado. Os exemplos do chat são hipotéticos e não representam uma implantação real. O projeto foi elaborado com auxílio de ferramentas de IA e deve ser revisado antes de ser usado como referência técnica.


## Evidências do chat

### Pergunta 2 — citação aberta do scikit-learn

![Chat com citação do scikit-learn](https://github.com/user-attachments/assets/351cc31e-bd93-4afb-b3e9-df7df0459f88)

### Pergunta 3 — citação aberta da documentação do Airflow

![Chat com citação do Airflow](https://github.com/user-attachments/assets/623eb693-3907-4814-8920-29e0cba808b2)

## Evidência da apresentação

Slide 9 — síntese de um pipeline completo. As miniaturas na lateral mostram os 11 slides gerados pelo Notebook.

![Slide 9](https://github.com/user-attachments/assets/dcbd7458-72f3-4415-a5b2-abd394f02c7c)
