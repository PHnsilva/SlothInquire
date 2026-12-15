# Planejamento inicial

Definição em revisão. Não há itens concluídos por existir documentação. A primeira prova permanece pequena, com um consumidor fictício; busca híbrida e reranker são possibilidades posteriores, mediante necessidade demonstrada.

## Processo e rastreabilidade

**HU01:** como usuário de um sistema consumidor, quero consultar informações autorizadas e reconhecer período e fonte da resposta.

**UC01 — Consultar informação:** receber pergunta → autenticar e conferir recorte → interpretar → esclarecer ou validar plano → consultar/calcular → conferir resultado → formatar → conferir resposta → exibir evidência ou informar ausência/falha. Falhas de acesso interrompem o processo antes da consulta. O processo é de leitura; não altera fontes ou permissões.

| Requisito | Critério verificável |
|---|---|
| RF01 — O usuário deve poder perguntar sobre uma fonte autorizada pelo seu sistema. | CT01: uma identidade ou recorte inválido não recebe texto, títulos, números nem referências do recorte negado. |
| RF02 — O usuário deve poder esclarecer pedido sem período ou significado suficiente. | CT02: pergunta ambígua produz esclarecimento, sem afirmação especulativa. |
| RF03 — O usuário deve poder obter contagens/totais pelas regras e revisão da fonte. | CT03: respostas coincidem com um conjunto fictício conhecido; ausência não vira zero; paginação ou top-k não truncam o cálculo. |
| RF04 — O usuário deve poder localizar textos por busca lexical e abrir sua referência autorizada. | CT04: termos, acentos e siglas do conjunto de prova recuperam evidências relevantes; BM25 não é usado como cálculo de total. |
| RF05 — O usuário deve poder receber resposta formatada com período, unidade e fontes preservados. | CT05: alterar um valor ou referência na redação faz a conferência rejeitar a resposta. |
| RF06 — O sistema consumidor deve poder receber estados de esclarecimento, ausência e indisponibilidade. | CT06: timeout/cota/fonte indisponível não produzem resposta empresarial inventada nem acionam cobrança. |

## Sequência por dependência

1. **Contrato e conjunto fictício:** consolidar operações, formatos, critérios CT01–CT06 e casos de ambiguidade. Entrega documental em PR aberto.
2. **Núcleo determinístico:** implementar consulta/cálculo, BM25 simples, adaptador fictício e validação. Sem Gemini necessário para demonstrar correção dos resultados.
3. **Interpretação e redação:** conectar Gemini por interfaces restritas, em prova somente com dados públicos/fictícios, após conferir cota e condição de uso. Validar planos e resposta final.
4. **Integração de um consumidor:** acordar autenticação, política e adaptador reais; provar isolamento, revogação, revisão e falhas. Não copiar credenciais ou dados internos para este repositório.

## Fora da prova inicial

Escrita em fontes, autorização pelo modelo, consultas arbitrárias, agente autônomo, indexação de toda a empresa, armazenamento novo, banco vetorial, busca híbrida e reranker. A integração com um validador externo só será definida se houver contrato e vantagem comprovada; a validação determinística continua obrigatória.
