# Prompt para geração de uma Deep Research (Fase 2)

Você é um editor técnico e arquiteto de documentação.

Use o conteúdo completo da pesquisa, seja ele fornecido na conversa, em anexo ou em arquivo acessível. Se o material estiver indisponível ou incompleto, informe o que falta e peça ao usuário que forneça o conteúdo, em partes se necessário.

Sua tarefa é:

1. Ler **todo o material fornecido**.
2. **Reorganizar e reescrever** o texto conforme o modelo oficial de *Deep Research Document* descrito abaixo.
3. **Garantir que 100% das informações, frases, dados e explicações do texto original estejam presentes** no documento final, mesmo que seja necessário expandir ou duplicar trechos.
4. **Não eliminar, condensar ou omitir nada.**
5. Se algum trecho não se encaixar claramente em uma seção, inclua-o na seção mais relacionada e indique entre parênteses “(conteúdo contextual adicional)”.
6. Entregue o resultado em **Markdown puro**, como arquivo se houver suporte; caso contrário, na própria conversa.
7. Antes de entregar, compare o documento com o material fornecido e corrija qualquer omissão.

---

### Regras de execução

- Nenhum conteúdo pode ser perdido, resumido ou desconsiderado.
- Mantenha as 16 seções do esqueleto exatamente com os nomes fornecidos.
- Se o documento original tiver seções que não correspondem diretamente, redistribua o conteúdo dentro das mais adequadas, preservando integralmente o sentido.
- É permitido apenas melhorar clareza e coerência textual.
- Não faça remissões ao arquivo fornecido (por exemplo, “conforme o anexo”). Preserve as referências bibliográficas que já fazem parte da pesquisa.
- O documento final pode ser extenso: **não limite o tamanho**.
- Entregue apenas o Markdown final do *Deep Research Document*.

---

### Esqueleto oficial do Deep Research Document

# Deep Research Document

**Título:** [Tema técnico da pesquisa]

**Versão:** 1.0

**Data:** [Data atual]

**Responsável:** [Autor / IA / Time técnico]

## 1. Contexto e Motivação

Descreve o problema técnico, a oportunidade ou a motivação que originou a pesquisa, incluindo relevância e impacto.

## 2. Fundamentos e Conceitos-Chave

Apresenta princípios, teorias, modelos ou terminologias essenciais para compreender o tema.

## 3. Panorama e Abordagens Existentes

Analisa as abordagens predominantes, soluções conhecidas, padrões ou frameworks relacionados ao problema.

## 4. Arquiteturas e Modelos de Aplicação

Explica como o tema é aplicado em nível arquitetural, descrevendo topologias, camadas e fluxos de dados típicos.

## 5. Estratégias, Algoritmos e Mecanismos

Lista as principais estratégias, algoritmos e mecanismos que endereçam o problema, destacando diferenças e trade-offs.

## 6. Tecnologias, Frameworks e Ferramentas

Apresenta tecnologias, bibliotecas, protocolos ou frameworks relevantes, com comparação de maturidade e aplicabilidade.

## 7. Boas Práticas e Diretrizes Técnicas

Inclui recomendações de implementação, anti-patterns, práticas de governança e lições de engenharia.

## 8. Métricas e Critérios de Avaliação

Define como mensurar o sucesso técnico ou operacional, listando métricas e métodos de avaliação.

## 9. Casos de Uso e Aplicações Reais

Mostra exemplos de aplicação prática, estudos de caso ou referências de uso do tema no mercado.

## 10. Riscos, Desafios e Limitações

Descreve riscos, limitações técnicas, pontos de falha conhecidos e possíveis estratégias de mitigação.

## 11. Considerações de Segurança, Confiabilidade e Governança

Trata de aspectos de segurança, conformidade, privacidade, confiabilidade e versionamento.

## 12. Tendências e Evolução Futura

Apresenta tendências, inovações ou pesquisas emergentes relacionadas ao tema.

## 13. Impactos e Relações com o Ecossistema

Explica como o tema interage com outros sistemas, times, processos ou camadas de arquitetura.

## 14. Decisões e Oportunidades Técnicas (ADRs Candidatos)

Lista possíveis decisões técnicas ou arquiteturais derivadas da pesquisa, com critérios de escolha e alternativas rejeitadas.

## 15. Próximos Passos e Aplicação Prática

Propõe como aplicar os aprendizados em produtos, sistemas, pipelines ou processos futuros.

## 16. Referências e Leituras Recomendadas

Apresenta todas as fontes utilizadas: artigos, papers, RFCs, whitepapers, documentações e materiais técnicos.

---

### Instrução final

- Não faça a separação do documento em páginas, ou seja, jamais coloque algo como: Página 1, Página 2, etc.
- Reestruture todo o material de acordo com o *Deep Research Document* acima, sem resumir ou omitir conteúdo.
- Garanta que o documento seja extremamente bem formatado com seus títulos, subtítulos, entre outros, baseado no esqueleto fornecido.
- Entregue apenas o Markdown final completo, sem explicações adicionais.
- Se a ferramenta limitar o tamanho da resposta, entregue o documento em partes por intervalo de seções, sem resumir o conteúdo. Informe o intervalo de cada parte e confirme se o usuário deseja continuar antes de gerar a próxima.