# Encurtador de links

## Problema
Links longos quebram em mensagens, e-mails e materiais impressos, e não dá para medir quantos acessos eles receberam.

## Objetivo
Permitir que uma pessoa transforme uma URL longa em um link curto, compartilhe esse link e acompanhe quantos acessos ele recebeu.

## Usuários
- Criador do link: gera links curtos e acompanha os acessos
- Visitante: clica no link curto e chega ao destino

## Histórias
- Como criador, quero encurtar uma URL para compartilhar um link menor
- Como criador, quero escolher o código do link para usar um nome legível
- Como criador, quero ver quantos acessos meu link recebeu
- Como visitante, quero ser redirecionado ao destino sem passar por tela intermediária

## Requisitos funcionais
- RF-01: o sistema recebe uma URL de destino e devolve um link curto
- RF-02: o código do link tem 7 caracteres gerados automaticamente, usando apenas A-Z e 1-9 (sem o zero)
- RF-03: o criador pode informar um código próprio, entre 4 e 20 caracteres, usando apenas A-Z e 1-9 (sem o zero)
- RF-04: acessar um link curto existente redireciona para a URL de destino
- RF-05: cada redirecionamento de um link válido incrementa o contador daquele link, sem distinguir pessoa, repetição ou robô
- RF-06: o criador pode definir data e hora de expiração para o link, em UTC
- RF-07: o sistema devolve o total de acessos de um link a qualquer pessoa que informe o código (decisão consciente: a contagem é pública, pois não há identificação do criador)
- RF-08: os links continuam válidos após reinício da aplicação

## Regras de negócio
- RN-01: o código do link é único em todo o sistema e nunca é reutilizado, nem após a expiração
- RN-02: a URL de destino precisa usar http ou https
- RN-03: a partir do instante de expiração, o link não redireciona e não conta acesso
- RN-04: o contador de acessos nunca diminui
- RN-05: letras minúsculas em códigos são tratadas como maiúsculas, na criação, no acesso e na consulta (`promo` e `PROMO` são o mesmo código)
- RN-06: cada criação gera um novo link, com código e contador próprios, mesmo que a URL de destino já tenha sido encurtada

## Casos de borda
- Código já em uso: recusar a criação e explicar o motivo
- Código próprio com caractere ou tamanho inválido: recusar a criação e explicar o motivo
- Código inexistente no acesso: responder que o link não existe
- Link expirado no acesso: responder que o link expirou, com mensagem diferente da de link inexistente
- URL de destino com mais de 2048 caracteres: recusar
- Data e hora de expiração iguais ou anteriores ao momento da criação: recusar na criação

## Fora de escopo
- Cadastro e login de usuários
- Domínio personalizado
- Relatório com origem geográfica de acesso
- Edição do destino de um link já criado

## Critérios de aceite
- Criar um link e acessá-lo redireciona para o destino informado
- Dois links não podem ter o mesmo código
- Link com data de expiração vencida responde erro e não incrementa o contador
- Após reiniciar a aplicação, um link criado antes continua funcionando
- Acessar um link com o código em minúsculas redireciona da mesma forma que em maiúsculas
- Um código próprio com caractere inválido, como `PROMO-10`, é recusado com o motivo
- O código de um link expirado não pode ser usado em um novo link
- Link expirado e link inexistente exibem mensagens diferentes
- Encurtar a mesma URL duas vezes gera dois links com contadores independentes
- Qualquer pessoa que informe o código obtém o total de acessos
