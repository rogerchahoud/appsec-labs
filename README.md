# AppSec Labs — Roger Chahoud

Laboratórios autorizados de **Segurança de Aplicações (AppSec)** e **Segurança Ofensiva**, documentados em formato de relatório técnico de consultoria: contexto, evidência, impacto, causa raiz e correção recomendada.

Bacharel em Ciência da Computação (Universidade Estácio de Sá, 2024–2026; transferência CEFET-RJ) com mais de 4 anos na MODEC atuando com desenvolvimento Python/Next.js, APIs e manutenção/evolução de controles de **AppSec / DevSecOps em CI/CD**. Formação contínua em **Novo Pentest Profissional (DESEC Security — em andamento)** e cursos de conclusão **Cisco Networking Academy** (*CyberOps Associate*, *CCNA 1*, *Endpoint Security*).

**Ferramentas e referências:** Burp Suite, OWASP Top 10, OWASP API Security Top 10, MITRE CWE e CVSS v3.1.

---

## Projeto em Destaque — DevSecOps & CI/CD Security Gate

- **[`fastapi-devsecops-lab`](https://github.com/rogerchahoud/fastapi-devsecops-lab)** — API REST em Python (**FastAPI + SQLite + JWT**) com duas branches (`main` segura vs `vulnerable` para demonstração em PR), cobrindo **SQL Injection (`CWE-89`), IDOR/BOLA (`CWE-639`), Broken JWT `alg: none` (`CWE-347`), SSRF (`CWE-918`), hardcoded secrets (`CWE-798`), dependência vulnerável (`CVE-2022-29217`) e headers defensivos (`CWE-693`)**.
- Pipeline no GitHub Actions com **Ruff, Mypy, Pytest (segurança), Semgrep (SARIF), Bandit, Gitleaks, `pip-audit` + CycloneDX SBOM e OWASP ZAP Baseline** — veja o [PR #1](https://github.com/rogerchahoud/fastapi-devsecops-lab/pull/1) demonstrando o *Security Gate* bloqueando o merge.

---

## Relatórios

| # | Vulnerabilidade | CWE / OWASP | Nível | Severidade (CVSS) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | [SQL Injection em parâmetro de categoria](relatorios/01-sql-injection-portswigger.md) | `CWE-89` / `A03:2021` | Apprentice | Alta (`7.5`) | Concluído |

---

## Regras e Escopo Ético

- Apenas ambientes autorizados (**PortSwigger Web Security Academy, DVWA, Juice Shop, TryHackMe, DESEC**).
- Nenhum alvo real e nenhum dado confidencial ou proprietário de empresa/cliente.

**Contato:** [LinkedIn](https://www.linkedin.com/in/rogerchahoud/) · [GitHub](https://github.com/rogerchahoud)
