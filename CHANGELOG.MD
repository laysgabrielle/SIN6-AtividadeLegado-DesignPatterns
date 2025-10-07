# Changelog

O formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/)

## [1.0.0] - 2025-09-29
### Adicionado
- Nova funcionalidade de notificação quando um pedido é realizado


### Corrigido
- Sem correções

### Modificado
- Sem modificações

## [1.1.0] - 2025-10-06

### Adicionado
- Implementação completa do **Padrão de Projeto Strategy (Estratégia)** para gerenciar diferentes canais de notificação (E-mail, SMS, Push).
- Inclusão da interface `NotificacaoStrategy.java`.
- Criação dos novos serviços concretos: `EmailService`, `SmsService` e `PushService`.

### Corrigido
- Sem correções críticas de bug.

### Modificado
- Refatoração da classe `NotificacaoService` para utilizar **Injeção de Dependência** de uma lista de `NotificacaoStrategy`, removendo o acoplamento direto aos serviços de E-mail, SMS e Push.
- A classe agora itera sobre a lista de estratégias, desacoplando o processo de envio de notificação (resolução do ponto fraco de design identificado na revisão anterior).