# Ataque de Força Bruta — Relatório de Incidente de Segurança

## Visão geral

Atividade prática desenvolvida durante o **Google Cybersecurity Professional Certificate**, com foco na análise e documentação de um incidente de segurança envolvendo o comprometimento de um site.

## Cenário analisado

No cenário simulado, um invasor obteve acesso à conta administrativa do site por meio de tentativas repetidas de login utilizando senhas padrão. Após conseguir acesso, alterou o código da página para inserir um JavaScript malicioso que induzia os visitantes a baixar e executar um arquivo apresentado como uma atualização do navegador.

A análise identificou que os visitantes eram redirecionados do domínio `yummyrecipesforme.com` para `greatrecipesforme.com`.

## Protocolos de rede identificados

- **DNS (Domain Name System):** realiza a resolução dos nomes de domínio para os endereços IP correspondentes.
- **HTTP (Hypertext Transfer Protocol):** permite a comunicação de requisição e resposta utilizada no acesso aos recursos dos sites.
- **TCP (Transmission Control Protocol):** fornece transporte confiável dos dados entre os dispositivos envolvidos na comunicação.

## Análise do incidente

A sequência observada no tráfego de rede incluiu a consulta DNS ao domínio original, uma requisição HTTP para acessar o site, o download do arquivo apresentado como atualização e, em seguida, novas consultas DNS e requisições HTTP relacionadas ao domínio de destino.

O incidente foi associado a um ataque de força bruta contra a conta administrativa. A ausência de um mecanismo para limitar tentativas consecutivas de autenticação malsucedidas contribuiu para o comprometimento da conta.

## Medida de mitigação recomendada

Implementar uma **política de bloqueio de conta** após um número definido de tentativas consecutivas de login malsucedidas. O bloqueio pode ser temporário e acompanhado de atrasos progressivos entre novas tentativas.

Como medidas complementares, também são recomendados o uso de senhas fortes e exclusivas, autenticação multifator e monitoramento de atividades de autenticação suspeitas.

## Relatório da atividade

O relatório de incidente elaborado durante a atividade está disponível em PDF:

[**Abrir relatório de incidente (PDF)**](<Security incident report template - Google Docs.pdf>)

---

*Atividade realizada em ambiente educacional simulado. O conteúdo tem finalidade de aprendizagem e documentação de conceitos de cybersecurity.*
