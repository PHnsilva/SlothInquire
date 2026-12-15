# SlothInquiry

Serviço de consultas reutilizável, integrado aos sistemas como ferramenta. Interpreta perguntas, consulta fontes autorizadas, calcula respostas numéricas e apresenta informações com referências verificáveis.

**Estado: contrato inicial, sem API, mecanismo de busca ou integração com modelo implementados.** Este repositório público contém somente especificações e exemplos fictícios. Nenhuma conta, chave, cobrança ou implantação foi criada.

“Inquiry” é o substantivo inglês para uma pergunta ou pedido de informação ([Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/inquiry)); “inquire” é o verbo “perguntar” ([Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/inquire)). O nome descreve o serviço como produto e evita a associação técnica de “query” a banco de dados. Mantemos “Sloth” como marca de família. A busca pública por correspondência exata não encontrou outro repositório “SlothInquiry”; isso não é uma pesquisa jurídica de marca ou domínio.

## Fluxo proposto

1. O sistema consumidor envia a pergunta e o contexto de navegação.
2. O serviço autentica o consumidor e confirma o recorte autorizado da pessoa na fonte/política vigente.
3. Gemini interpreta a pergunta como um pedido estruturado com operação, assunto, período e filtros. Ambiguidades geram esclarecimento.
4. O serviço valida o pedido e executa uma operação permitida: consulta/cálculo sobre registros estruturados ou busca lexical BM25 em textos autorizados.
5. O validador confere valores, filtros, período, evidências e revisão da fonte.
6. Gemini interpreta o resultado validado e prepara a resposta formatada.
7. A conferência final verifica números, período e referências da resposta. Se ela falhar, a resposta não é liberada como informação confirmada.
8. O consumidor exibe a resposta e as fontes ou o pedido de esclarecimento.

O modelo não concede acesso nem executa código/consultas arbitrárias. BM25 localiza textos relevantes; contagens e totais consideram todos os registros autorizados do recorte, não apenas os primeiros resultados da busca. Uma segunda IA não garante correção.

## Primeiro recorte

- Um consumidor e um adaptador de dados fictícios para a prova inicial.
- Consultar registros por identificador/período, contar por situação, somar uma medida compatível e localizar textos.
- Interpretação e redação substituíveis; Gemini é o provedor pretendido, sujeito às condições de dados e cotas.
- Busca lexical simples com normalização de termos e vocabulário configurável por consumidor.
- Validação determinística, fontes/revisão e resposta explícita quando não houver evidência suficiente.

Busca híbrida, vetores, reranker, agentes autônomos, escrita em sistemas de origem e múltiplos conectores ficam fora da primeira prova. Não criar banco ou serviço pago para executar a avaliação.

## Contrato e integração

Cada consumidor mantém sua interface, regras de negócio e permissões. O SlothInquiry recebe operações de leitura por adaptadores e devolve respostas estruturadas; não substitui o cadastro nem o armazenamento principal dos sistemas.

- [Contrato de consulta e exemplos fictícios](docs/contrato.md)
- [Implantação, proteção de dados e custo](docs/implantacao.md)
- [Requisitos e sequência de validação](docs/planejamento.md)
- [Catálogo da documentação](docs/README.md)

Para dados internos, uma integração com modelo externo só poderá ser ativada após demonstrar que as condições de tratamento desses dados atendem ao uso. A faixa gratuita do Gemini não é assumida como adequada a informações confidenciais.
Serviço reutilizável de consultas: interpretação, busca lexical, cálculos verificáveis e respostas com fontes.
