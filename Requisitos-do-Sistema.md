# 🧩 Requisitos do Sistema

## 📘 Escopo

O sistema de controle da Cervejaria BeboSim permitirá:
- Gerenciar produtos, produção, equipes e vendas;
- Registrar clientes e pedidos;
- Controlar campanhas publicitárias e promoções;
- Emitir relatórios administrativos e operacionais.

---

## 🧠 Requisitos Funcionais

| ID | Requisito | Descrição |
|----|------------|------------|
| RF01 | Cadastro de produtos | Permitir cadastrar cervejas, refrigerantes e águas |
| RF02 | Cadastro de unidades de produção | Gerenciar fábricas e suas produções |
| RF03 | Gestão de embalagens | Controlar tipo, material e custo |
| RF04 | Cadastro de equipes de venda | Registrar equipes e gerentes regionais |
| RF05 | Cadastro de clientes | Somente pessoas jurídicas (CNPJs) |
| RF06 | Emissão de pedidos | Vendedores podem registrar pedidos de venda |
| RF07 | Controle de campanhas | Registrar campanhas, preços e retorno |
| RF08 | Relatórios gerenciais | Exibir relatórios de produção, vendas e desempenho |

---

## ⚙️ Requisitos Não Funcionais

| ID | Requisito | Descrição |
|----|------------|------------|
| RNF01 | Interface Web | Sistema responsivo e compatível com dispositivos móveis |
| RNF02 | Segurança | Controle de acesso com autenticação e níveis de permissão |
| RNF03 | Performance | O sistema deve responder em até 3 segundos |
| RNF04 | Persistência | Banco de dados relacional e consistente |
| RNF05 | Integridade | Operações devem garantir consistência dos dados |
| RNF06 | Escalabilidade | Sistema preparado para expansão de módulos |

---

## 🧾 Exemplo de História de Usuário

> **Como** gerente de produção  
> **quero** cadastrar novos produtos  
> **para que** o sistema registre automaticamente fórmulas e estoques.