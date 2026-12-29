# Notas sobre as Evidências

## Trecho de pacotes fornecido pelo curso

A atividade inclui uma captura de tela da saída de pacotes apresentada no exercício do Certificado Profissional de Cibersegurança do Google. Ela descreve consultas DNS repetidas do endereço `192.51.100.15` para `203.0.113.2` por UDP, seguidas por mensagens ICMP informando que a porta UDP 53 está inacessível.

## Tratamento das evidências

O PDF incluído nesta pasta registra o trecho de pacotes analisado durante a atividade. O material foi mantido como evidência educacional do exercício.

## Interpretação das evidências

O trecho de pacotes sustenta as seguintes observações:

- As consultas DNS têm como destino a porta UDP 53.
- O cliente recebe mensagens ICMP indicando que a porta está inacessível.
- A falha descrita se repete em três tentativas.

O trecho não confirma, de forma independente, a causa raiz do problema. Consulte o [relatório do incidente](../docs/incident-report.md) para entender a diferença entre constatações e hipóteses.