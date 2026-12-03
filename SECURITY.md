# Política de Segurança

## Reportando uma vulnerabilidade

Este repositório é uma demonstração técnica e prova de conceito. Caso encontre
uma vulnerabilidade de segurança ou exposição acidental de credenciais, não abra
uma issue pública.

Reporte o problema de forma privada usando o recurso **Report a vulnerability**
na aba **Security** deste repositório no GitHub (GitHub Private Vulnerability
Reporting).

## Escopo e avisos

- Nunca versione connection strings, chaves de API (`x-api-key`), segredos de
  Bot Framework ou certificados neste repositório.
- Antes de adaptar esta arquitetura para ambientes produtivos, revise controles
  de rede, rotação de credenciais, Azure Key Vault, identidade gerenciada e
  conformidade conforme [DISCLAIMER.md](DISCLAIMER.md).
