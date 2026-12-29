# Relatório de Incidente — Falha na Resolução DNS

## 1. Visão geral

Este relatório documenta um cenário educacional de diagnóstico de problemas, apresentado no Certificado Profissional de Cibersegurança do Google. Os usuários relataram que não conseguiam acessar `www.yummyrecipesforme.com` e que recebiam um erro informando que a porta de destino estava inacessível.

## 2. Objetivo

Identificar o serviço de rede afetado e o comportamento dos protocolos envolvidos, interpretar o trecho de captura de pacotes fornecido e registrar constatações fundamentadas nas evidências.

## 3. Cenário

O navegador precisa resolver o nome de domínio antes de estabelecer uma conexão com o site. No cenário apresentado, as consultas DNS são enviadas ao servidor DNS utilizando UDP. Em seguida, a saída dos pacotes mostra mensagens ICMP informando que a porta UDP 53 está inacessível.

## 4. Constatações

- Endereço IP do cliente: `192.51.100.15`
- Endereço IP do servidor DNS: `203.0.113.2`
- Porta de destino do DNS: `53/UDP`
- Tipo de consulta: solicitação de registro DNS do tipo A
- Resposta de erro: destino ICMP inacessível — porta UDP 53 inacessível
- A mesma falha aparece em três tentativas.

As evidências indicam que a consulta DNS não conseguiu alcançar a porta de destino do serviço DNS. Como a resolução do nome não foi concluída, o navegador não conseguiu obter o endereço IP necessário para prosseguir com a conexão normal ao site.

## 5. Serviço e protocolos afetados

**Serviço afetado:** resolução de nomes DNS.

**Protocolo utilizado pela consulta:** UDP, porta de destino 53.

**Protocolo que informa o erro de entrega:** ICMP.

É importante diferenciar os dois: o UDP transporta a solicitação DNS, enquanto o ICMP comunica o erro de porta inacessível.

## 6. Possíveis causas que precisam ser investigadas

O trecho de pacotes não comprova a causa raiz do problema. Entre as possíveis explicações estão:

- O serviço DNS não estava em execução ou não estava escutando na porta UDP 53.
- Uma regra de firewall ou de controle de acesso à rede bloqueou ou rejeitou o tráfego.
- Um problema de configuração do servidor DNS ou da rede deixou a porta de destino indisponível.

Essas possibilidades são apenas hipóteses. Para confirmar a causa, seria necessário verificar o estado do serviço DNS, as regras de firewall, a configuração do servidor e o caminho de rede.

## 7. Conclusão

O incidente afeta a resolução DNS. O cliente envia solicitações DNS por UDP para a porta de destino 53, mas recebe mensagens ICMP indicando que a porta está inacessível. As evidências disponíveis identificam o serviço e o comportamento da comunicação que falhou, mas não são suficientes para determinar a causa raiz definitiva.

## 8. Reflexão sobre o aprendizado

Esta atividade demonstra como a análise de pacotes pode ajudar a diferenciar um serviço da camada de aplicação (DNS), seu protocolo de transporte (UDP) e uma mensagem de erro de rede (ICMP). Também reforça a importância de fundamentar as conclusões em evidências observáveis, sem tratar possíveis causas como fatos confirmados.

## Créditos

Atividade educacional realizada como parte do Certificado Profissional de Cibersegurança do Google, na Coursera. O cenário e o trecho de pacotes têm origem no material do curso; este relatório é uma explicação elaborada de forma independente.