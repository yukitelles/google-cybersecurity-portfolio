# Análise de Pacotes — DNS, UDP e ICMP

## Objetivo

Este documento interpreta os detalhes dos pacotes descritos na atividade do curso. A análise é baseada no cenário e na descrição da saída dos pacotes fornecidos, e não em uma captura independente de uma rede em funcionamento.

## Comunicação observada

| Campo | Valor / interpretação |
|---|---|
| IP do cliente | `192.51.100.15` |
| IP do servidor DNS | `203.0.113.2` |
| Protocolo da consulta | UDP |
| Porta de destino | 53 |
| Consulta DNS | Solicitação de registro A |
| Protocolo do erro | ICMP |
| Mensagem de erro | `udp port 53 unreachable` (porta UDP 53 inacessível) |
| Tentativas repetidas | Três |

## Interpretação da sequência

1. O cliente envia uma consulta DNS ao servidor DNS configurado.
2. A consulta utiliza UDP e tem como destino a porta 53, porta convencional do serviço DNS.
3. A resposta apresentada na captura é uma mensagem de erro ICMP indicando que a porta UDP de destino está inacessível.
4. O erro descrito se repete nas tentativas seguintes.
5. Como o nome de domínio não é resolvido, o navegador não consegue obter o endereço IP de destino necessário para continuar o acesso normal ao site.

## Diferença entre os protocolos

- **DNS** é o serviço da camada de aplicação responsável por traduzir nomes de domínio em registros de recursos, como endereços IPv4 em um registro do tipo A.
- **UDP** transporta a consulta DNS neste cenário.
- **ICMP** informa ao cliente o problema de entrega.

A mensagem ICMP não é uma resposta DNS contendo um endereço IP. Ela informa que a porta UDP de destino não pôde ser alcançada.

## Limitação da análise

Uma captura que mostra uma porta UDP inacessível não revela, por si só, o motivo dessa indisponibilidade. A disponibilidade do serviço, as políticas do firewall do dispositivo, a filtragem de rede e as configurações devem ser verificadas antes de atribuir uma causa raiz.

## Principal conclusão

O serviço afetado é o DNS; a solicitação que falhou foi enviada por UDP para a porta 53; e o ICMP comunica a condição de porta inacessível.