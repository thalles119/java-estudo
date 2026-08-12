# 🏦 JiraBank — Sistema Bancário no Terminal

> Projeto âncora de estudos em **Java**, construído aula a aula durante a
> [Maratona Java Virado no Jiraya (DevDojo)](https://www.youtube.com/playlist?list=PL62G310vn6nFIsOCC0H-C2infYgwm8SWW).
> O objetivo é evoluir o mesmo sistema conforme novos conceitos são aprendidos,
> transformando teoria em prática de verdade. 🚀

---

## 🎯 Sobre o projeto

O **JiraBank** é um sistema bancário de linha de comando (terminal) que começa
simples — apenas guardando o saldo de um cliente — e cresce a cada bloco de
conteúdo estudado, até virar um sistema completo com múltiplas contas, histórico
de transações e regras de negócio reais (saque, depósito, transferência e
validação de dados).

A proposta é **aprender construindo**: cada novo conceito da linguagem vira uma
nova funcionalidade do banco.

---

## 📈 Roadmap de evolução

O sistema evolui acompanhando os blocos temáticos do curso:

| Bloco estudado            | Funcionalidade adicionada                                   | Conceitos praticados            |
|---------------------------|-------------------------------------------------------------|---------------------------------|
| Tipos primitivos          | Armazenar dados do cliente (nome, saldo, nº da conta)       | Variáveis, `String`, `double`   |
| Operadores                | Calcular saldo após depósito/saque e aplicar taxas          | Aritméticos e relacionais       |
| Condicionais              | Validações ("saldo insuficiente") e menu de opções          | `if` / `else`, `switch`         |
| Estruturas de repetição   | Menu interativo que roda até o usuário sair                 | `while`, `do-while`, `for`      |
| Arrays                    | Suporte a vários clientes e histórico de transações         | Arrays, `foreach`               |
| POO                       | Refatoração em classes: `Conta`, `Cliente`, `Banco`         | Classes, objetos, encapsulamento|
| Coleções                  | Lista dinâmica de contas e busca por CPF                    | `ArrayList`, `HashMap`          |
| Exceptions                | Tratamento de erros (entrada inválida, saldo negativo)      | `try/catch`, exceções           |

> ✅ = concluído &nbsp;&nbsp; 🔧 = em andamento &nbsp;&nbsp; ⏳ = planejado

---

## 🗂️ Estrutura do repositório

```
java-estudos/
├── README.md
├── jirabank/            # projeto âncora (evolui toda semana)
│   └── src/
├── semana-01-fundamentos/
├── semana-02-arrays/
├── semana-03-poo/
└── ...
```

Cada pasta `semana-XX` guarda os exercícios e projetinhos daquela semana.
A pasta `jirabank/` é o projeto principal, que recebe incrementos contínuos.

---

## 🛠️ Tecnologias

- **Java** (JDK 15+)
- **IntelliJ IDEA Community**
- Terminal / linha de comando

---

## 🚀 Como executar

```bash
# a partir da pasta do projeto
javac src/Main.java
java -cp src Main
```

---

## 📚 Progresso de estudos

| Semana | Aulas assistidas | Bloco temático        | Status |
|--------|------------------|-----------------------|--------|
| 01     | 00 – 26          | Fundamentos + Condicionais | 🔧    |
| 02     | 27 – 45          | Repetição + Arrays    | ⏳     |
| ...    | ...              | ...                   | ...    |

---

## 👤 Autor

**Thalles de Assis Gonçalves**
Estudos de Java com foco em desenvolvimento backend e mercado financeiro.

---

> 💡 *Projeto de estudo pessoal — construído um pouco a cada dia. Constância > intensidade.*
