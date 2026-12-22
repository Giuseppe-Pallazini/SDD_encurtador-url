# Tarefas

Listadas na ordem de execução. Os IDs são estáveis: tarefa removida não tem o ID reaproveitado.

| ID | Tarefa | Origem | Depende de | Concluída quando |
|---|---|---|---|---|
| T-01 | Criar solution, projetos e estrutura de pastas | Constituição | | Solution compila e `dotnet test` executa |
| T-03 | Gerar código aleatório de 7 caracteres | RF-02, D-03 | T-01 | Teste unitário cobre formato e alfabeto |
| T-04 | Validar URL de destino | RN-02, borda URL longa | T-01 | Teste unitário aceita http, https e 2048 caracteres, e recusa outros esquemas, texto que não é URL e 2049 caracteres |
| T-02 | Modelar a entidade Link e a migração | RF-01, RF-08, D-01, D-04 | T-01 | Migração aplica no banco e o índice único recusa código repetido |
| T-05 | Criar link com código automático | RF-01, RN-01, RN-02, RN-06, D-07 | T-02, T-03, T-04 | Teste de integração cria e retorna 201; URL inválida retorna 400; a mesma URL duas vezes gera códigos diferentes; teste unitário cobre colisão com nova tentativa e com tentativas esgotadas |
| T-06 | Aceitar código próprio com formato válido e unicidade | RF-03, RN-01, RN-05, D-04, D-06, bordas código em uso e código inválido | T-05 | Testes aceitam 4 e 20 caracteres; recusam 3, 21, zero e `PROMO-10` com 400 e o motivo; `promo` após `PROMO` retorna 409 com o motivo; criações simultâneas do mesmo código geram um só link |
| T-11 | Definir expiração na criação | RF-06, D-08, borda expiração não futura | T-05 | Testes gravam data futura em UTC e recusam com 400 data igual ao momento da criação, anterior ou fora de UTC |
| T-07 | Redirecionar por código | RF-04, RF-08, RN-05, D-06, D-10, borda código inexistente | T-05, T-06 | Testes de integração: retorna 302 para o destino, em maiúsculas e em minúsculas; código inexistente retorna 404 com mensagem; link continua funcionando após recriar a aplicação sobre o mesmo banco |
| T-08 | Incrementar contador de forma atômica | RF-05, RN-04, RN-06, D-02 | T-07 | Teste concorrente não perde contagem; dois links da mesma URL têm contadores independentes |
| T-12 | Recusar acesso a link expirado | RN-01, RN-03, D-08, D-09, borda link expirado | T-06, T-08, T-11 | Testes cobrem o instante exato da expiração: retorna 410 com mensagem diferente da do 404 e não conta acesso; criar link com o código expirado retorna 409 |
| T-09 | Endpoint público de estatísticas | RF-07, RN-05, D-06 | T-08, T-12 | Testes de integração: sem autenticação retorna 200 com o total, em maiúsculas e em minúsculas e para link expirado; código inexistente retorna 404 |

## Removidas
- T-10 (cache em memória dos links mais acessados): sem requisito de origem na especificação
