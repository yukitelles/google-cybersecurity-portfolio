# Análise de Tráfego de Rede — Diagnóstico de DNS

## Visão geral

Atividade prática desenvolvida durante o **Google Cybersecurity Professional Certificate**, com foco na análise de tráfego de rede e no diagnóstico de uma falha de resolução DNS.

O estudo utiliza um trecho de saída do `tcpdump` apresentado no exercício do curso. O objetivo é identificar o serviço afetado, interpretar os protocolos envolvidos e registrar conclusões fundamentadas nas evidências disponíveis.

> **Escopo:** atividade educacional baseada em um cenário simulado e em material do curso. Nenhum sistema real foi testado e este trabalho não representa uma investigação em ambiente de produção.

## Cenário analisado

Usuários relataram que não conseguiam acessar o domínio `www.yummyrecipesforme.com`. Na captura fornecida, o cliente envia consultas DNS ao servidor configurado utilizando UDP. Em seguida, são observadas mensagens ICMP informando que a porta UDP 53 está inacessível.

## Principais observações

| Elemento | Observação |
|---|---|
| IP do cliente | `192.51.100.15` |
| IP do servidor DNS | `203.0.113.2` |
| Serviço envolvido | DNS |
| Protocolo da consulta | UDP |
| Porta de destino | 53 |
| Tipo de consulta | Registro DNS do tipo A |
| Mensagem de erro | ICMP — porta UDP 53 inacessível |
| Repetições observadas | Três tentativas |

## Interpretação técnica

1. O cliente envia uma consulta DNS ao servidor configurado.
2. A consulta utiliza UDP e tem como destino a porta 53.
3. O servidor/endereço de destino retorna uma mensagem ICMP indicando que a porta UDP está inacessível.
4. A condição se repete nas tentativas seguintes.
5. Como a resolução do nome não é concluída, o navegador não obtém o endereço IP necessário para continuar o acesso normal ao site.

**Ponto importante:** DNS é o serviço de resolução de nomes; UDP transporta a consulta neste cenário; ICMP comunica a condição de erro. A mensagem ICMP não é uma resposta DNS.

## Possíveis causas

A captura comprova a falha de comunicação com a porta UDP 53, mas não determina sozinha a causa raiz. Entre as hipóteses que precisariam ser verificadas estão:

- Serviço DNS indisponível ou sem escuta na porta UDP 53;
- Regra de firewall ou controle de acesso rejeitando o tráfego;
- Configuração incorreta do servidor DNS ou da rede.

Para confirmar a origem, seria necessário verificar o estado do serviço, as regras de firewall e as configurações de rede.

## Documentos da atividade

- [Relatório do incidente](docs/incident-report.md)
- [Análise dos pacotes](docs/packet-analysis.md)
- [Notas sobre as evidências](evidence/README.md)
- [Abrir captura de pacotes em PDF](evidence/captura-pacotes-dns.pdf)

## Aprendizados

- Identificar endereços IP de origem e destino em uma captura;
- Reconhecer consultas DNS e a porta UDP 53;
- Diferenciar o protocolo de transporte da consulta da mensagem de erro ICMP;
- Interpretar evidências sem assumir uma causa raiz não comprovada;
- Documentar um problema técnico de rede de forma estruturada.

## Créditos

Atividade educacional realizada como parte do **Certificado Profissional de Cibersegurança do Google**, na Coursera. O cenário e o trecho de pacotes têm origem no material didático do curso; as explicações e a documentação deste repositório foram organizadas de forma independente.

---

*Esta atividade documenta um exercício de aprendizagem. Não representa experiência profissional em resposta a incidentes nem uma investigação de infraestrutura real.*