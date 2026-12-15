# Implantação e condições de uso

## Estado atual

Repositório público com documentação inicial. Nenhum serviço, modelo, credencial, banco, conta de cobrança, domínio ou conector foi provisionado. Não existe API utilizável nem integração publicada com os sistemas consumidores.

## Custo e dados

Preservar custo incremental zero na prova. Não ativar billing, comprar créditos ou depender de um componente pago. BM25 pode ser executado por biblioteca local/serviço próprio sem API de busca paga; o volume, memória e tempo precisam ser medidos antes de escolher hospedagem.

A [API Gemini tem faixa gratuita para modelos selecionados](https://ai.google.dev/gemini-api/docs/pricing). [Cotas variam por modelo/projeto e a capacidade não é garantida](https://ai.google.dev/gemini-api/docs/rate-limits). O protótipo deve tratar esses limites e não supor gratuidade ilimitada.

Os [termos dos serviços gratuitos](https://ai.google.dev/gemini-api/terms#unpaid-services) orientam não enviar informações confidenciais, sensíveis ou pessoais. Conteúdo e respostas podem ser usados na melhoria de produtos e por revisores humanos. A primeira prova com Gemini, se autorizada, usa somente dados fictícios ou públicos. Essa restrição vale para a pergunta, contexto, trechos e resultado final enviados ao modelo.

Código público não torna públicos os dados usados por uma instalação. Chaves ficam exclusivamente no servidor; não no frontend, URL, exemplo ou repositório. O acesso a modelos com dados reais depende de condições de tratamento apropriadas comprovadas; não há autorização implícita para contratar uma alternativa.

## Implantação candidata

- Interface de consulta consumida pelos sistemas por uma API independente.
- Orquestração e autorização no servidor; adaptadores de fontes substituíveis.
- Fontes originais continuam sob responsabilidade dos consumidores. Um índice é material derivado, separado por aplicação/recorte/revisão e sujeito à mesma autorização.
- Hospedagem gratuita, incluindo Worker quando aplicável, é candidata sujeita a testes de CPU, memória, rede, cotas e tamanho do índice. Nenhum provedor está definido ou publicado.
- Modelo, busca e validador devem ter interfaces substituíveis. Indisponibilidade da IA não bloqueia as telas e funções principais dos consumidores.

## Condições antes de publicar uma integração

1. Confirmar quem chama, em nome de quem, qual audiência e quais operações a credencial permite.
2. Demonstrar isolamento entre consumidores e recortes, incluindo revogação e cache.
3. Validar respostas conhecidas e rejeição de ambiguidades/inconsistências.
4. Medir custo, tempo, cotas e comportamento em falha sem cobrança automática.
5. Comprovar tratamento de dados adequado para o provedor utilizado.
6. Entregar em branch/PR aberto e identificar separadamente a prova local, a API publicada e a integração real.
