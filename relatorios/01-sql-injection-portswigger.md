# 01 — SQL Injection em parâmetro de categoria (PortSwigger Academy)

**Severidade:** Alta · **OWASP:** A03:2021 Injection · **Status:** em andamento

## Resumo executivo
<!-- 2–3 linhas: onde estava, o que permitiu, por que importa. Preencher após o lab. -->

## Contexto
Lab autorizado do PortSwigger Web Security Academy. Aplicação de e-commerce fictícia com filtro de categoria de produtos.

## Evidência
<!-- Requisição original × payload, resposta do servidor, passo a passo reproduzível. Colar recortes, sem dados reais. -->

1. Requisição normal:
2. Payload utilizado:
3. Resposta observada:

## Impacto
<!-- Só o que o lab demonstrar: leitura de dados, bypass, etc. -->

## Causa raiz
Concatenação de entrada do usuário diretamente na query SQL, sem parametrização.

## Recomendação
- Queries parametrizadas / prepared statements.
- Validação de entrada (allowlist quando aplicável).
- Menor privilégio para a conta do banco usada pela aplicação.
- Testes de segurança automatizados no CI (SAST/DAST).

## Referências
- OWASP SQL Injection Prevention Cheat Sheet
- PortSwigger Web Security Academy — SQL Injection

## Checklist
- [ ] Resolver o lab no Burp Suite
- [ ] Capturar evidência (requisição/resposta)
- [ ] Escrever impacto e correção com base no que foi demonstrado
- [ ] Publicar e atualizar a tabela do README
