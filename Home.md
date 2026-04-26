# 🗓️ DASH - Sistema de Reservas (TP2_ADC)

Bem-vindo à documentação oficial do **Sistema de Reservas DASH**. 

Este projeto foi desenvolvido em **Python 3.13** e foca-se na gestão eficiente de marcações entre Clientes e Estabelecimentos, garantindo a integridade dos dados através de princípios sólidos de Programação Orientada a Objetos (POO).

---

## 🚀 Visão Geral
A aplicação permite que proprietários de negócios registem os seus estabelecimentos e que clientes realizem e giram marcações de forma segura e intuitiva.

### Stack Tecnológica
* **Linguagem:** Python 3.13
* **Paradigma:** Orientação a Objetos (POO)
* **Principais conceitos:** Encapsulamento, Classes e Gestão de Exceções.

---

## 👥 Requisitos Funcionais (User Stories)

| Ator | Objetivo | Funcionalidade |
| :--- | :--- | :--- |
| **Utilizador** | Autenticação | Login via email/password para identificação de perfil. |
| **Cliente** | Gestão de Agenda | Área pessoal para visualizar e gerir marcações. |
| **Cliente** | Cancelamento | Remoção de marcações em caso de indisponibilidade. |
| **Dono** | Gestão de Negócio | Criar e editar informações do estabelecimento (nome, morada, horário). |

---

## 🛠️ Implementação Técnica

### Gestão de Exceções e Integridade
Todas as entradas de dados nos *setters* das classes `Cliente`, `Estabelecimento` e `Marcação` são validadas imediatamente. 
