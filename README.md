# Desafio NotebookLM - Investimentos para Iniciantes

> Caderno tematico criado no NotebookLM reunindo fontes abertas sobre investimentos para iniciantes, com objetivos de estudo, perguntas estrategicas, prompts reutilizaveis e miniguia estruturado.

---

## Sobre o Desafio

O desafio propoe a criacao de um caderno tematico no NotebookLM, reunindo de tres a cinco fontes abertas em texto ou PDF sobre um assunto financeiro introdutorio.

A partir desse material, sao:
- Definidos **objetivos de estudo**
- Elaboradas **perguntas estrategicas**
- Testadas **variacoes de prompts**, registrando as respostas e suas referencias

O resultado esperado e um miniguia de estudo com resumos estruturados, glossario de conceitos e um conjunto de prompts reutilizaveis que apoiem futuras revisoes.

> A atividade enfatiza o uso da IA como ferramenta de aprendizagem ativa, aliando pensamento critico, curadoria de fontes e organizacao do conhecimento.

---

## Tema Escolhido

**Investimentos para Iniciantes** - com foco em produtos do mercado financeiro brasileiro, renda fixa, renda variavel, juros compostos e tributacao.

---

## Fontes Utilizadas

Todas as fontes sao abertas e publicas, disponibilizadas por orgaos oficiais do governo brasileiro:

| # | Titulo | Origem | Formato |
|---|--------|--------|---------|
| 1 | Caderno de Educacao Financeira | Banco Central do Brasil | PDF |
| 2 | Guia do Investidor - Renda Fixa | CVM | Web |
| 3 | Tesouro Direto - Como funciona | Tesouro Nacional | Web |
| 4 | Vida e Dinheiro - Financas Pessoais | Governo Federal / ENEF | Web |
| 5 | Serie Cidadania Financeira n5 | Banco Central do Brasil | PDF |

---

## Objetivos de Estudo

- [x] Compreender o que e investimento e por que supera a poupanca no longo prazo
- [x] Diferenciar renda fixa de renda variavel e identificar o perfil de risco de cada uma
- [x] Entender o papel dos juros compostos e do tempo como aliados do iniciante
- [x] Conhecer os principais produtos: Tesouro Direto, CDB, LCI/LCA, Fundos e Acoes
- [x] Aplicar o conceito de diversificacao para reduzir riscos na carteira
- [x] Identificar custos, impostos (IR regressivo) e taxas que impactam a rentabilidade real

---

## Perguntas Estrategicas

| Categoria | Pergunta |
|-----------|----------|
| Conceitual | Qual a diferenca pratica entre CDB e Tesouro Selic para um iniciante com reserva de emergencia? |
| Comparativo | Por que LCI e LCA podem ser mais vantajosas que o CDB mesmo com rendimento nominal menor? |
| Analitico | Como o tempo de investimento impacta a tabela regressiva de IR e a escolha do prazo ideal? |
| Pratico | Qual sequencia ideal para quem comeca do zero: onde alocar os primeiros R$ 1.000? |
| Estrategico | Como montar uma carteira simples e diversificada com renda fixa e um ETF? |
| Critico | Quais sao os erros mais comuns do investidor iniciante e como as fontes sugerem evita-los? |

---

## Prompts Reutilizaveis

Conjunto de prompts testados e validados para uso no NotebookLM. Substitua os campos entre `[ ]` conforme sua necessidade.

**01 - Exploracao Inicial**
```
Com base nas fontes carregadas, faca um resumo de no maximo 200 palavras
explicando o conceito de [TEMA] de forma acessivel para alguem que nunca
investiu. Use linguagem simples e cite ao menos uma fonte.
```

**02 - Comparacao entre produtos**
```
Compare [PRODUTO A] e [PRODUTO B] em uma tabela com os criterios:
liquidez, risco, rentabilidade esperada, protecao FGC e tributacao.
Use apenas informacoes presentes nas fontes.
```

**03 - Explicacao com exemplos numericos**
```
Explique como funciona [CONCEITO] com um exemplo numerico pratico.
Mostre o calculo passo a passo e indique em qual parte das fontes
esse conceito e abordado.
```

**04 - Quiz de fixacao**
```
Crie 5 perguntas de multipla escolha sobre [TEMA] com base nas fontes.
Para cada questao, inclua 4 alternativas, a resposta correta e uma
breve justificativa referenciando a fonte.
```

**05 - Extracao de termos**
```
Liste todos os termos tecnicos relacionados a [TEMA] que aparecem nas
fontes. Para cada termo, forneca a definicao conforme usada no material
e indique a fonte de origem.
```

**06 - Plano de acao pessoal**
```
Com base nas fontes, sugira um plano de acao em 4 etapas para alguem
com renda de R$ [VALOR]/mes que quer comecar a investir. Fundamente
cada etapa em uma das fontes carregadas.
```

---

## Glossario de Conceitos

| Termo | Definicao |
|-------|-----------|
| CDI | Taxa de referencia dos investimentos de renda fixa, proxima a Selic |
| Selic | Taxa basica de juros da economia, definida pelo Banco Central a cada 45 dias |
| CDB | Certificado de Deposito Bancario - emprestimo ao banco com rendimento % do CDI |
| FGC | Fundo Garantidor de Creditos - garante ate R$ 250 mil por CPF por instituicao |
| ETF | Exchange Traded Fund - fundo negociado em bolsa que replica um indice |
| FII | Fundo de Investimento Imobiliario - distribui rendimentos mensais isentos de IR |
| IPCA | Principal indice de inflacao do Brasil, medido mensalmente pelo IBGE |
| Liquidez | Facilidade de converter um investimento em dinheiro sem perda de valor |
| Diversificacao | Distribuir capital em diferentes ativos para reduzir o risco total |
| Rentabilidade real | Retorno apos descontar inflacao, impostos e taxas |
| Aporte | Valor investido periodicamente - a consistencia supera o valor inicial |
| Perfil de risco | Classificacao do investidor: conservador, moderado ou arrojado |

---

## Entregaveis

| Arquivo | Descricao |
|---------|-----------|
| `miniguia-investimentos-iniciantes.pdf` | Miniguia completo com resumos, glossario e prompts |
| `README.md` | Documentacao estruturada do desafio |

---

## Aprendizados

- O NotebookLM e mais eficiente quando as perguntas sao especificas e contextualizadas com as fontes
- Prompts com estrutura de saida definida (tabela, lista, quiz) geram respostas mais aproveitaveis
- A qualidade das fontes impacta diretamente na profundidade das respostas
- Usar IA como ferramenta de revisao ativa e mais eficaz do que leitura passiva

---

## Ferramentas

- [NotebookLM](https://notebooklm.google.com) - Google
- [DIO](https://dio.me) - Plataforma do desafio

---

## Autor

**Set Hudson**
Estudante de Analise e Desenvolvimento de Sistemas

---

*Desafio realizado como parte da trilha de IA Generativa na DIO - 2025*
