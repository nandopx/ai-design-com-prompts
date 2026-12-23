# Guia de uso dos prompts de arquitetura

Este guia organiza os prompts em uma sequência prática para projetos novos e sistemas legados. Use-os por partes: comece com o escopo necessário para a decisão ou entrega atual e aprofunde a documentação conforme necessário.

## Projeto novo

### Sequência principal

1. **Defina o problema e o resultado esperado com o PRD.** Use [`prd-feature-interview.md`](./archtecture/prd-feature-interview.md) para registrar público, problema, objetivos, escopo, métricas e critérios de aceitação.
2. **Desenhe a arquitetura de alto nível com o HLD.** Use [`hld-interview.md`](./archtecture/hld-interview.md), tendo o PRD como contexto, para descrever limites do sistema, componentes, integrações, dados, fluxos, segurança e observabilidade.
3. **Detalhe cada feature com um FDD.** Use [`fdd-interview.md`](./archtecture/fdd-interview.md), fornecendo o PRD e o HLD relevantes. O FDD registra como a feature se encaixa na arquitetura e especifica seus fluxos, contratos, erros, dependências e critérios de aceite técnicos.
4. **Gere diagramas a partir do FDD, se forem úteis.**
   - Use [`c4-diagram-generate.md`](./archtecture/c4-diagram-generate.md) para representar a estrutura nos níveis C4 que o FDD sustenta.
   - Use [`mermaid-diagram-generate.md`](./archtecture/mermaid-diagram-generate.md) para representar fluxos, interações, decisões ou variações de comportamento.

Não é obrigatório gerar os dois tipos de diagrama. Escolha os que esclarecem decisões ou comportamentos importantes, sem inferir detalhes que não estejam no FDD.

### Quando incluir Deep Research

Se uma questão técnica incerta puder mudar uma decisão de arquitetura ou implementação, pesquise antes de fechar o HLD ou FDD:

1. Use [`deep-research-phase1-interview.md`](./archtecture/deep-research-phase1-interview.md) para preparar o briefing da pesquisa.
2. Realize a pesquisa com a ferramenta ou o processo disponível.
3. Use [`deep-research-phase2-complement.md`](./archtecture/deep-research-phase2-complement.md) para organizar o material pesquisado no documento estruturado.
4. Registre no HLD ou FDD a decisão tomada, sua justificativa e os trade-offs relevantes.

A Fase 1 prepara o briefing; a Fase 2 organiza a pesquisa fornecida. Nenhuma das duas substitui a realização da pesquisa.

## Projeto legado sem documentação

Comece por um fluxo crítico ou que será alterado em breve. Evite tentar documentar todo o sistema antes de obter um primeiro mapa útil.

1. **Reúna evidências do comportamento atual.** Siga o fluxo pelo código, testes e configurações; consulte logs, métricas e pessoas que operam ou usam o sistema quando estiverem disponíveis. Separe o que foi confirmado do que foi inferido ou ainda precisa ser verificado. O código demonstra o comportamento implementado, mas não necessariamente a regra de negócio desejada.
2. **Descreva a arquitetura existente com o HLD.** Use [`hld-interview.md`](./archtecture/hld-interview.md) para mapear os limites, componentes, integrações, dados e fluxos atuais com base nas evidências. Identifique lacunas em vez de preenchê-las com suposições não verificadas.
3. **Documente o fluxo atual com um FDD.** Use [`fdd-interview.md`](./archtecture/fdd-interview.md), fornecendo o HLD e as evidências do fluxo. Especifique que o objetivo é descrever o **estado atual**, identificando fatos confirmados, inferências e perguntas em aberto.
4. **Gere diagramas a partir desse FDD**, se ajudarem a compreender o sistema: C4 para estrutura; Mermaid para sequências, decisões e exceções.
5. **Quando houver uma mudança proposta, defina o estado futuro.** Use [`prd-feature-interview.md`](./archtecture/prd-feature-interview.md) para explicitar o problema, o resultado esperado, o escopo da mudança e os critérios de aceitação. Depois, crie ou atualize um FDD que diferencie o comportamento futuro do atual e registre o que deve permanecer compatível.

Deep Research é opcional no legado. Use-a para investigar uma dúvida específica que possa afetar uma decisão, como substituir uma integração; ela não comprova como o sistema existente se comporta.

## Referência rápida

| Prompt | Para que serve | Entrada principal |
| --- | --- | --- |
| `prd-feature-interview.md` | Problema, valor, escopo e critérios de aceitação | Necessidade de negócio ou mudança desejada |
| `hld-interview.md` | Arquitetura e visão técnica de alto nível | PRD no projeto novo; evidências do sistema no legado |
| `fdd-interview.md` | Desenho técnico verificável de uma feature | PRD e HLD, ou evidências e HLD do estado atual |
| `deep-research-phase1-interview.md` | Preparar o briefing para uma pesquisa | Dúvida técnica que possa afetar uma decisão |
| `deep-research-phase2-complement.md` | Organizar material de pesquisa já obtido | Conteúdo da pesquisa realizada |
| `c4-diagram-generate.md` | Diagramas da estrutura do sistema | FDD |
| `mermaid-diagram-generate.md` | Diagramas de fluxo e comportamento | FDD |

Em qualquer etapa, forneça aos prompts apenas documentos e fatos acessíveis. Peça esclarecimentos quando faltarem dados, marque hipóteses como hipóteses e não trate inferências como fatos confirmados.
