# Módulo 3: A Engenharia de Prompt para o Dia a Dia

Agora que você conhece as ferramentas e os custos, é hora de aprender a **"falar a língua das máquinas"**. A Engenharia de Prompt não é sobre mágica, é sobre **clareza e estrutura**.

---

## 🏛️ Lição 1: O Esqueleto do Prompt (Framework RTF)

![Esqueleto do Prompt](file:///i:/Projetos/Cursos/CursoIA/modulo_03/img/skeleton_prompt.png)

A forma mais simples de garantir uma resposta excelente é seguir o esqueleto **RTF**:

1.  **Role (Papel)**: Dê uma personalidade ou profissão para a IA.
    *   *Ex: "Aja como um Senior Marketing Manager..."*
2.  **Task (Tarefa)**: Diga exatamente o que ela deve fazer.
    *   *Ex: "...crie um plano de postagens para o Instagram."*
3.  **Format (Formato)**: Defina como você quer receber a resposta.
    *   *Ex: "...em formato de tabela com colunas para Título, Legenda e Data."*

**O Pulo do Gato**: Quando você dá um "Papel" para a IA, ela ativa um subconjunto de conhecimentos específicos no seu "cérebro digital", tornando a resposta muito mais técnica e precisa.

---

## 🏛️ Lição 2: Ensinando com Exemplos (Few-Shot)

![Ensinando por Padrões](file:///i:/Projetos/Cursos/CursoIA/modulo_03/img/pattern_teacher.png)

Às vezes, explicar é difícil. Nesses casos, **mostre**. A técnica *Few-Shot* consiste em dar 2 ou 3 exemplos do que você quer antes de fazer o pedido real.

**Exemplo Prático**:
> "Classifique o sentimento dos e-mails abaixo:
> 
> E-mail: 'O produto chegou quebrado!' -> Sentimento: Negativo
> E-mail: 'Adorei a entrega rápida.' -> Sentimento: Positivo
> E-mail: 'Gostaria de saber o prazo.' -> Sentimento:"

**O Pulo do Gato**: A IA é uma mestre em identificar padrões. Dar exemplos é a forma mais rápida de "programar" o comportamento dela sem precisar de códigos complexos.

---

## 🏛️ Lição 3: Pensando Passo a Passo (Chain-of-Thought)

![Trilhos do Pensamento](file:///i:/Projetos/Cursos/CursoIA/modulo_03/img/thought_rails.png)

A IA pode se perder em problemas complexos. Para evitar isso, peça para ela **raciocinar antes de responder**.

**A Frase Mágica**: *"Pense passo a passo antes de dar a resposta final."*

**O Pulo do Gato**: Ao pedir o passo a passo, a IA usa mais tokens de "processamento interno", o que reduz drasticamente erros de lógica e cálculos matemáticos. É como pedir para alguém "respirar fundo" antes de responder uma pergunta difícil.

---

## 🏛️ Lição 4: O Guarda-Costas contra Alucinações

![Fronteiras de Segurança](file:///i:/Projetos/Cursos/CursoIA/modulo_03/img/security_boundaries.png)

IA inventa coisas (alucinações) quando se sente "pressionada" a dar uma resposta. Para evitar isso, crie trilhos de segurança.

*   **Regra de Ouro**: *"Se você não tiver certeza ou não encontrar a informação no texto, diga explicitamente: 'Eu não sei'."*
*   **Restrições**: *"Não use termos técnicos complexos"* ou *"Mantenha a resposta abaixo de 100 palavras"*.

**O Pulo do Gato**: Ser "honesto e verdadeiro" com a IA permite que ela também seja honesta com você. Dar permissão para ela "não saber" é a melhor forma de evitar informações falsas.

---

## ✍️ Projeto Prático: Seu Assistente de Rotina

Vamos aplicar tudo o que aprendemos! Crie um prompt para organizar sua rotina matinal usando o framework RTF e a técnica passo a passo.

**Template para Testar**:
> "Aja como um Especialista em Produtividade e Gestão de Tempo.
> Sua tarefa é criar um cronograma para minha rotina matinal (das 07:00 às 09:00).
> Considere que eu quero incluir: 15min de leitura e 20min de exercícios.
> Pense passo a passo sobre como otimizar o tempo entre o café da manhã e a saída para o trabalho.
> Formate a saída como uma lista de verificação (Checklist)."

---
---

## 🏋️ Desafio de Fixação: Módulo 3

Transforme um "Prompt Preguiçoso" em um "Prompt Profissional":

1.  **Prompt Amador**: *"Escreva um texto sobre como economizar dinheiro."*
2.  **Sua Missão**: Reescreva esse prompt usando o framework **RTF** (Role, Task, Format) e a técnica **passo a passo**.
3.  **Dica**: Defina um papel (ex: Consultor Financeiro), uma tarefa clara e um formato (ex: lista de 5 dicas).

**Pulo do Gato**: Quanto mais tempo você gasta estruturando o prompt, menos tempo você gasta corrigindo a resposta da IA.
