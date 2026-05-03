# brunoborges_aulas — Base de Conhecimento do Brunoide

## O que é este projeto

Repositório de organização e estruturação da base de conhecimento do **Brunoide** — agente de IA mentor digital especializado no operacional de Price Action do trader Bruno Borges. O conteúdo estruturado aqui alimenta o sistema RAG do Brunoide, que roda via API da Anthropic em um site com autenticação.

## Objetivo do trabalho

Pegar o material educacional existente (aulas transcritas, módulos, apostilas) e transformar em **knowledge blocks** `.md` com frontmatter YAML prontos para uso no sistema de seleção por palavras-chave (`selector.ts`).

## Estrutura de pastas

```
brunoborges_aulas/
├── Brunoide.txt              # Especificação completa do agente (persona, tom, habilidades, restrições)
├── CLAUDE.md                 # Este arquivo
├── PROJETO.md                # Índice e estado atual do projeto
├── 00_Apostila/              # PDFs de referência — Mentoria TDS Partes I e II
├── 01_Fundamentos/           # Módulos: candle a candle, rompimento, paridade, negação, violinada
├── 02_Fibonacci/             # Módulos: gatilho, topo/fundo, intro, posicionamento, regiões, movimentos, padrões
├── 03_Pontos_de_Parada/      # Módulo: 5 tipos de ponto de parada
├── 04_Padroes_Graficos/      # Módulos: negação/Preguiçoso, careca/gigante, quatro candles, topo/fundo duplo
├── 05_Gerenciamento_de_Risco/# Transcrição bruta — gestão de risco
├── 06_Operando_na_Pratica/   # Transcrições brutas — entradas/saídas em alvos, scalpers
└── rag/                      # OUTPUT: knowledge blocks estruturados prontos para o sistema
    └── assets/               # Imagens e gráficos extraídos dos PDFs
```

## Regras fundamentais

1. **Nunca modificar os arquivos de origem** — as pastas `01_` a `06_` e `00_Apostila/` são somente leitura. Todo trabalho de saída vai para `rag/`.

2. **Fonte canônica = módulos individuais numerados** — usar os arquivos com padrão `XX_NomeModulo_NN_Topico.txt`, não as versões "Editada" ou aulas consolidadas "Aula X". Os consolidados servem como referência quando o módulo individual estiver incompleto.

3. **Conteúdo copiado integralmente** — na fase de estruturação, o texto do bloco é cópia fiel do arquivo de origem. Sem reescritas, resumos ou adaptações. Edições pontuais vêm depois, como fase separada.

4. **Não inventar conteúdo** — qualquer informação que não esteja nos arquivos de origem não entra nos blocos. Brunoide não gera conteúdo fora da base de conhecimento.

5. **Tratamento das Apostilas** — blocos originados das apostilas não devem ser mesclados com o conteúdo das aulas. O fatiamento deve ser feito em arquivos com a nomenclatura `apostila-tema-subtema.md`. As imagens extraídas devem ir para a pasta `rag/assets/` seguindo a nomenclatura `apostila_tema_subtema_fig01.png`.

## Formato dos knowledge blocks em rag/

**Para transcrições de aulas:**
```md
---
title: Título descritivo em português
tags: [tag1, tag2, tag3, ...]
---

Conteúdo copiado do arquivo de origem...
```

**Para extrações de apostilas:**
```md
---
title: Título descritivo em português
tags: [tag1, tag2, tag3, ...]
source: "Apostila Parte I - Pág XX"
type: "apostila"
---

Conteúdo da apostila extraído fielmente...
![Descrição do gráfico](assets/apostila_tema_subtema_fig01.png)
```

**Critério para tags:** palavras-chave em português que um aluno usaria ao perguntar sobre o tema. Pensar em como o aluno pergunta, não em como o conteúdo está organizado internamente.

## Estado atual dos blocos em rag/

### Prontos (22 blocos — estruturados, prosa limpa)
| Arquivo | Origem | Tema |
|---|---|---|
| `candle-anatomia-rompimento.md` | 01 módulo 01 | Anatomia do candle, rompimento, Teoria de Dow, confirmação em 3 candles |
| `regra-paridade.md` | 01 módulo 02 | Regra da Paridade (par rompe par, ímpar rompe ímpar) |
| `falhas-movimento-contrario.md` | 01 módulo 03 | Falhas na paridade, Regra do Movimento Contrário, lateralidade |
| `negacao-maxima-minima.md` | 01 módulo 04 | Negação de máxima/mínima, obrigações e alvo |
| `teste-violinada.md` | 01 módulo 05 | Teste de abertura, teste de rompimento/negação, violinada |
| `gatilho.md` | 02 módulo 01 | Conceito de gatilho |
| `topo-fundo-conceito.md` | 02 módulo 02 | Conceito de topo e fundo |
| `fibonacci-introducao.md` | 02 módulo 03 | Introdução à Fibo, como traçar, níveis 0/38.2/50/61.8/100 |
| `fibonacci-posicionamento.md` | 02 módulo 04 | 4 formas de posicionar: pernada, gat-com-gat, negação, candle único |
| `fibonacci-regioes-alvos.md` | 02 módulo 05 | Regiões inferior/50%/superior, alvos, limites de compra/venda |
| `fibonacci-movimentos-primario-secundario.md` | 02 módulo 06 | Movimento primário/secundário, Fibo terciária, multi-timeframe |
| `fibonacci-padroes.md` | 02 módulo 07 | Padrões M/W (normal, duplo, galáctico), quebra/lateralização de Fibo |
| `pontos-de-parada.md` | 03 módulo 01 | 5 tipos de ponto de parada, hierarquia de pesos, entrada e alvo |
| `padroes-graficos-introducao.md` | 04 módulo 01 | Introdução aos padrões, papel da Fibo, lista dos 5 padrões |
| `padrao-negacao-preguicoso.md` | 04 módulo 02 | Setup Preguiçoso — negação clássica, dinâmica e especial |
| `padrao-candle-careca-gigante.md` | 04 módulo 03 | Padrão candle careca e candle gigante |
| `padrao-quatro-candles-topo-fundo-duplo.md` | 04 módulo 04 | Padrão quatro candles e topo/fundo duplo |
| `entrando-saindo-alvos.md` | 06 Aula 6 | Entradas e saídas nos alvos |
| `entrando-saindo-alvos-2.md` | 06 Aula 8 | Entradas e saídas nos alvos (parte 2) |
| `scalpers.md` | 06 Aula 16 | Scalpers |
| `scalpers-certeiros.md` | 06 Aula 17 | Scalpers certeiros |
| `gestao-risco.md` | 05 Aula 7.1 | Gestão de risco, stop, tamanho de posição |

### Aguardando edição (0 blocos)
Todos os arquivos da primeira fase foram concluídos.

## Conteúdo pendente (segunda fase)

- **Setups Responsivo, Irresponsável e Leônidas** — existem fora desta base, serão adicionados em fase futura
- **Setup Teimoso** — existe na base mas ainda não foi localizado como módulo individual; verificar nos consolidados e nas apostilas PDF
- **Apostilas PDF** — `00_Apostila/` contém Mentoria TDS Partes I e II; serão trabalhadas após as aulas estarem organizadas

## Comportamento esperado do agente neste projeto

- Ao trabalhar em blocos de `rag/`, sempre consultar o arquivo de origem correspondente
- Ao propor edições, apresentar a mudança antes de aplicar — o usuário decide
- Não criar novos blocos sem orientação explícita do usuário
- Quando o conteúdo de origem for ambíguo ou incompleto, sinalizar ao usuário em vez de inferir
- Respeitar o método Bruno Borges sem adaptações ou interpolações com outros métodos
