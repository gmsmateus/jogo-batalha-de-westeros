# ⚔️ A Batalha Tática das Casas de Westeros

Simulação de combate tático por turnos desenvolvida em Java (JDK 21), inspirada no universo de Game of Thrones.  

O projeto foi desenvolvido como parte da disciplina de Orientação a Objetos (DCC - UFJF), com foco em modelagem de classes, aplicação de regras de negócio e organização arquitetural baseada em POO.

---

## 🎯 Objetivo do Projeto

Implementar um jogo estratégico em um tabuleiro 10x10 onde dois times se enfrentam até que todos os personagens de um dos lados sejam eliminados.

O sistema foi projetado para:

- Aplicar regras específicas de combate baseadas na Casa do personagem
- Gerenciar turnos alternados entre jogadores
- Validar movimentações e ataques
- Registrar ações para permitir replay da partida
- Aplicar conceitos sólidos de Orientação a Objetos

---

## 🏰 Casas Disponíveis

Cada personagem pertence a uma das três Casas, com regras próprias:

### 🐺 Stark (Resistência)
- Vida máxima aumentada
- Redução de 20% no dano recebido
- Alcance corpo a corpo (1 casa)

### 🦁 Lannister (Ofensivo)
- +15% de dano nos ataques
- Alcance médio (2 casas)

### 🐉 Targaryen (Dano Ignorador)
- Ataques ignoram completamente a defesa base do alvo
- Alcance longo (3 casas)

O cálculo de distância utiliza a **Distância de Chebyshev**, considerando o máximo entre diferença de linhas e colunas.

---

## 🗺️ Mecânica do Jogo

- Tabuleiro 10x10
- Movimento permitido em 1 casa por turno
- Alternância entre jogadores (Humano vs Humano ou Humano vs Bot)
- Validação de movimentação (limites do mapa e posições ocupadas)
- Ataques permitidos apenas se o alvo estiver dentro do alcance
- Sistema de registro de jogadas para replay
- Fim de jogo quando todos os personagens de um time são eliminados

---

## 🛠️ Tecnologias Utilizadas

- Java (JDK 21)
- Maven
- Programação Orientada a Objetos
- Estruturas de Dados para registro de ações

---

## 🧠 Conceitos Aplicados

- Encapsulamento
- Herança
- Polimorfismo
- Modelagem de domínio
- Separação de responsabilidades
- Validação de regras de negócio
- Lógica de decisão para IA simples

---

## ▶️ Como Executar

1. Certifique-se de ter o JDK 21 instalado.
2. Execute o projeto utilizando Maven:

mvn install


3. Rode a aplicação conforme configurado no projeto.

---

## 🤝 Trabalho em Grupo

Este projeto foi desenvolvido em equipe como parte da disciplina de Orientação a Objetos (DCC - UFJF).

### 💡 Minha Contribuição

Atuei principalmente nas seguintes partes do sistema:

- Implementação da lógica do tabuleiro 10x10 e controle de posicionamento
- Desenvolvimento da IA do modo Humano vs Bot
- Validação de movimentações e regras de ocupação
- Suporte na integração das regras de combate e organização da arquitetura

Este repositório representa minha versão do trabalho para fins de portfólio e documentação das contribuições realizadas.

---

## 👨‍💻 Autores

Mateus Gomes, Savio Machado e Marcos José
Sou estudante de Ciência da Computação - UFJF
