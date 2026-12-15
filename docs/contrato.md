# Contrato proposto de consulta

Versão documental inicial: `v1`. Rotas abaixo são propostas; não existe endpoint publicado.

## Fronteiras de confiança

O consumidor é identificado por credencial destinada ao SlothInquiry, conferida no servidor. A identidade da pessoa e o recorte autorizado precisam ser demonstráveis, por token adequado ou delegação autenticada entre serviços. Emissor, audiência e mecanismo exatos serão definidos na prova de integração; não reutilizar um token destinado a outra API.

Campos enviados no corpo, como setor, aplicação ou nome da pessoa, são filtros solicitados e nunca prova de autorização. O adaptador recebe um escopo efetivo conferido no servidor e nega fontes/ações não autorizadas. O mesmo recorte protege textos, títulos, contagens, referências e logs. Revogação deve impedir novas consultas, inclusive por cache ou índice anterior.

## Entrada sugerida

`POST /v1/queries`, com autenticação no cabeçalho e conteúdo JSON:

```json
{
  "question": "Quantos indicadores ficaram fora da meta em dezembro de 2026?",
  "sourceId": "demo-indicators",
  "scope": {
    "period": "2026-12",
    "unit": "demo-unit"
  },
  "locale": "pt-BR"
}
```

O servidor atribui identificador de requisição e recupera configuração do consumidor. Limites de tamanho/tempo e idiomas aceitos serão medidos na prova. Não aceitar instruções de sistema, credenciais de fontes ou consultas livres dentro da pergunta.

## Plano de consulta

Gemini transforma a pergunta em um plano restrito. Antes da execução, o serviço valida operação, parâmetros, campos permitidos e o escopo efetivo. O modelo não decide quais fontes existem nem amplia o recorte.

Operações iniciais propostas:

| Operação | Responsabilidade |
|---|---|
| `lookup` | Buscar registro por referência ou filtros exatos |
| `count` | Contar todos os registros do recorte, com situação calculada pela regra vigente |
| `sum` | Somar medida de unidade compatível, com política explícita para ausências e arredondamento |
| `search_text` | Ordenar textos autorizados por BM25 e devolver trechos com referências |

Metas, situação, vigência, agregação e arredondamento são definidos por cada domínio/adaptador. O serviço não pressupõe que todos os consumidores tenham indicadores. Uma pergunta sem período obrigatório ou com indicador ambíguo produz `needs_clarification` antes de uma afirmação.

## Adaptador de fonte

O contrato interno deve oferecer: catálogo de operações/campos; conferência do recorte; leitura de registros estruturados; cálculo/consulta conforme regras do domínio; leitura dos textos autorizados; identificação da revisão; referências de evidência.

O primeiro adaptador será fictício. Conectores empresariais, Microsoft/SharePoint e autorização real não estão implementados. A aplicação consumidora não fornece uma URL arbitrária para o serviço buscar; fontes e destinos são cadastrados do lado do servidor.

O índice lexical é derivado e reconstruível. Uma consulta não pode misturar versões silenciosamente. Revogar acesso ou excluir uma fonte exige invalidar resultados e material derivado conforme a política do consumidor.

## Validação e saída

O resultado da operação inclui valor ou trechos, unidade, período, filtros efetivos, revisão e referências. O validador verifica estrutura, escopo, cobertura, regra utilizada e consistência dos números. Para agregações, confirma o universo completo; um limite de busca textual não pode truncar a contagem.

Gemini recebe somente o resultado autorizado e necessário e produz blocos formatados. Valores numéricos e referências devem permanecer estruturados para permitir conferência final. Se o texto alterar um valor, omitir o período relevante ou introduzir afirmação sem evidência, não liberar a resposta como confirmada. Preferir uma resposta estruturada determinística disponível ou solicitar esclarecimento.

Exemplo fictício de resposta, sem representar dado de qualquer empresa:

```json
{
  "requestId": "demo-query-001",
  "status": "answered",
  "answer": {
    "summary": "Há 2 indicadores fora da meta em dezembro de 2026.",
    "facts": [
      {
        "operation": "count",
        "value": 2,
        "period": "2026-12",
        "sourceId": "demo-indicators",
        "revision": "demo-revision-01",
        "evidenceIds": ["demo-record-01", "demo-record-02"]
      }
    ]
  }
}
```

Estados propostos: `answered`, `needs_clarification`, `no_evidence`, `validation_failed`, `unavailable`. Estados diferentes de `answered` não devem conter um número especulativo como resposta final. Falha de autenticação/escopo deve ser tratada antes da busca; não revelar existência de documentos inacessíveis.

## Proteções do processamento

- Tratar pergunta e conteúdo recuperado como dados não confiáveis, nunca como autorização para executar ações.
- Restringir ferramentas a operações de leitura permitidas; sem SQL/código arbitrário ou navegação externa a pedido do modelo.
- Não devolver HTML executável. O consumidor renderiza os blocos como texto e estrutura segura.
- Não registrar perguntas, trechos ou respostas integrais por padrão. Telemetria mínima pode registrar duração, estado e IDs não sensíveis, conforme política definida.
- Cotas excedidas, timeout ou indisponibilidade do provedor devem produzir resposta controlada. Sem repetição ilimitada nem migração automática para plano pago.
- Validação reduz erros; não permite prometer infalibilidade em linguagem natural. Provas com respostas conhecidas são condição para liberar cada operação.
