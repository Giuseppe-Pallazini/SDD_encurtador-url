# Plano técnico

## Contexto
Implementa a especificação do encurtador de links, respeitando a constituição do projeto.

## Arquitetura
- API HTTP em Minimal API, um arquivo de endpoints por recurso
- Camada de aplicação com LinkService, dona das regras RN-01 a RN-06 e da validação dos dados de criação
- Camada de dados com EF Core e um repositório por agregado
- Endpoint só recebe a requisição, chama o serviço e traduz o resultado em resposta

## Decisões
- D-01: SQL Server como armazenamento, porque o RF-08 exige persistência entre reinícios
- D-02: contador incrementado por UPDATE atômico no banco, e não lido e reescrito na aplicação, para atender a RN-04 sob acesso concorrente
- D-03: código automático gerado com o alfabeto `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, subconjunto do permitido no RF-02 sem I, O e 1, para reduzir erro de digitação em link lido em voz alta. Não se aplica ao código próprio, que aceita todo o A-Z e 1-9 (RF-03)
- D-04: unicidade do código garantida por índice único no banco, além da checagem no serviço, porque a checagem sozinha tem corrida
- D-05: removida. Previa chave de gerenciamento, que contradiz o RF-07 (a contagem é pública)
- D-06: código convertido para maiúsculas no serviço antes de validar, gravar ou buscar, para atender a RN-05 em um único ponto
- D-07: se o código automático colidir com um existente, o serviço gera outro, até 5 tentativas; esgotadas, responde 500 e não cria o link. Colisão de código próprio não gera nova tentativa: é recusada
- D-08: link está expirado quando o instante atual em UTC é igual ou posterior a ExpiresAtUtc (RN-03). O instante atual vem de TimeProvider, para testar a expiração sem esperar
- D-09: links nunca são apagados, nem após expirar, para que o código não seja reutilizado (RN-01)
- D-10: redirecionamento com 302, e não 301, porque o navegador guarda o 301 em cache e os acessos seguintes não seriam contados (RF-05)

## Modelo de dados
Link
- Id, Code (único, até 20 caracteres, sempre em maiúsculas), TargetUrl (até 2048 caracteres), CreatedAtUtc, ExpiresAtUtc (nulo), AccessCount (inicia em 0)

## Contratos
Todo erro é devolvido como ProblemDetails, com mensagem em português.

- POST /api/links
  - entrada: targetUrl, code opcional, expiresAtUtc opcional (ISO 8601 em UTC, com sufixo Z)
  - 201: shortUrl, code
  - 400: URL sem http ou https ou com mais de 2048 caracteres; código próprio com caractere ou tamanho inválido; expiração fora de UTC, igual ou anterior ao momento da criação
  - 409: código próprio já em uso, inclusive por link expirado
- GET /{code}
  - 302: redireciona para targetUrl e conta o acesso
  - 404: link não existe
  - 410: link expirou, com mensagem diferente da do 404; não conta o acesso
- GET /api/links/{code}/stats, público, sem autenticação
  - 200: code, accessCount, inclusive para link expirado
  - 404: link não existe

## Riscos
- Concorrência na criação com o mesmo código, mitigada por D-04 e D-07
- Crescimento da tabela de links sem política de limpeza, fora de escopo por ora; qualquer limpeza futura precisa preservar os códigos usados (D-09)
- Contagem visível a quem souber ou adivinhar o código, aceito conscientemente no RF-07
