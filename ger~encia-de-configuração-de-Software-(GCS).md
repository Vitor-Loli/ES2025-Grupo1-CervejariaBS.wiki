## 🧠 Objetivo

Garantir a integridade, rastreabilidade e controle de todas as modificações no projeto.

---

## 🔹 Controle de Versão

- Utilização do **Git** como sistema de versionamento.
- Repositório principal hospedado no **GitHub**.

### Modelo de Branching (GitFlow)

| Branch | Função |
|---------|--------|
| `main` | Versão de produção |
| `develop` | Desenvolvimento ativo |
| `feature/*` | Novas funcionalidades |
| `release/*` | Preparação de versão |
| `hotfix/*` | Correções urgentes |

---

## 🔹 Controle de Mudanças
- Cada modificação deve estar associada a uma **issue**.  
- Revisões obrigatórias via **Pull Request** antes da integração.

---

## 🔹 Integração Contínua (CI/CD)
- Automatizada via **GitHub Actions**
- Executa testes e builds a cada push
- Envia feedback sobre falhas ou sucesso do deploy