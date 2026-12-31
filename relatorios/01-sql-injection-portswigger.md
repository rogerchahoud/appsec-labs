# 01 — SQL Injection em parâmetro de categoria (PortSwigger Academy)

| Campo | Detalhe |
| :--- | :--- |
| **CWE** | `CWE-89` (SQL Injection) |
| **OWASP** | `A03:2021` – Injection |
| **Severidade** | **Alta** (`CVSS v3.1: 7.5`) |
| **Vetor CVSS v3.1** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| **Nível do Lab** | Apprentice (PortSwigger Web Security Academy) |
| **Status** | Concluído em 30/12/2026 |

> **Justificativa CVSS:** explorável remotamente pela rede (`AV:N`), baixa complexidade (`AC:L`), sem autenticação (`PR:N`) nem interação do usuário (`UI:N`), com impacto alto apenas em confidencialidade (`C:H`) no escopo demonstrado (leitura de registros ocultos, sem alteração ou indisponibilidade comprovadas).

## Resumo executivo
O filtro de categoria de uma aplicação de e-commerce fictícia concatenava a entrada do usuário diretamente na query SQL. Com um payload simples foi possível alterar a lógica do `WHERE`, contornar o filtro de produtos não lançados (`released = 1`) e expor registros que deveriam estar ocultos.

## Contexto
Lab autorizado do PortSwigger Web Security Academy: *"SQL injection vulnerability in WHERE clause allowing retrieval of hidden data"*. A aplicação lista produtos por categoria e oculta os ainda não lançados. A query por trás do filtro é equivalente a:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

## Evidência
1. **Requisição normal:** `GET /filter?category=Gifts` — lista apenas os produtos da categoria Gifts já lançados.
2. **Payload utilizado:** `GET /filter?category=Gifts'+OR+1=1--`
3. **Resposta observada:** a aplicação retornou todos os produtos da tabela, incluindo os não lançados, e o lab foi marcado como resolvido.

A query resultante é equivalente a:

```sql
SELECT * FROM products WHERE category = 'Gifts' OR 1=1 --' AND released = 1
```

- A aspa (`'`) fecha a string e permite injetar código SQL no lugar de um valor.
- O `OR 1=1` adiciona uma condição sempre verdadeira; com `OR`, basta uma condição verdadeira para a linha ser retornada, então todas as linhas da tabela voltam.
- O `--` comenta o restante da query, removendo o filtro `AND released = 1`.

**Observação:** um payload mais restrito, `Gifts'--`, também contorna o filtro de lançados, mas retorna apenas os produtos da categoria Gifts (lançados e ocultos). O `OR 1=1` demonstra impacto maior: expõe a tabela inteira, de todas as categorias, sem exigir conhecimento prévio dos valores existentes.

## Impacto
Leitura não autorizada de dados ocultos da aplicação. Em um cenário real, a mesma falha em um parâmetro concatenado poderia expor registros restritos e, dependendo das permissões da conta do banco e do tipo de query, evoluir para extração de dados de outras tabelas.

## Causa raiz
Concatenação de entrada do usuário diretamente na query SQL, sem parametrização. A entrada deixa de ser tratada como dado e passa a ser interpretada como código pelo banco.

## Recomendação
- Usar queries parametrizadas / *prepared statements*, separando código de dados.
- Validar a entrada com *allowlist* quando os valores possíveis são conhecidos (ex.: categorias cadastradas).
- Aplicar menor privilégio à conta do banco usada pela aplicação.
- Incluir testes de segurança no CI (SAST/DAST) e revisão de código focada em pontos de concatenação.

Exemplo de correção (Python, parametrizado):

```python
cursor.execute(
    "SELECT * FROM products WHERE category = %s AND released = 1",
    (category,),
)
```

## Referências
- MITRE CWE-89 — SQL Injection: https://cwe.mitre.org/data/definitions/89.html
- OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- PortSwigger Web Security Academy — SQL Injection: https://portswigger.net/web-security/sql-injection

## Checklist
- [x] Resolver o lab
- [x] Registrar evidência (requisição e payload)
- [x] Classificar com CWE-89, OWASP A03:2021 e CVSS v3.1
- [x] Escrever impacto e correção com base no que foi demonstrado
- [x] Publicar e atualizar a tabela do README
