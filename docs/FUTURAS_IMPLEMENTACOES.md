# Futuras Implementações — Path Match

## 1. Propósito do Documento

Este documento tem como objetivo registrar ideias, evoluções e melhorias planejadas para futuras versões do projeto **Path Match**. Ele funciona como um backlog técnico e funcional de referência para o time e colaboradores.

> **Nota:** Os itens descritos aqui representam propostas e especificações conceituais para ciclos futuros de desenvolvimento e **não estão implementados no código atual**.

---

## 2. Melhorias na Jogabilidade — Retorno Direto na Seleção de Cartas

### Proposta
Permitir que o jogador retorne diretamente a um ponto específico do caminho que está construindo, clicando na carta para a qual deseja voltar, sem precisar desfazer a seleção passo a passo a partir da última carta selecionada ou limpar todo o caminho atual.

### Comportamento Esperado
- Durante a montagem de um caminho entre cartas, cada carta selecionada passa a compor a sequência ativa.
- Caso o jogador monte um caminho longo e perceba que deseja alterar a rota a partir de uma carta intermediária, ele poderá **clicar diretamente nessa carta anterior**.
- Ao clicar em uma carta já presente no caminho ativo (que não seja a última):
  - O caminho é **truncado** até a carta clicada (mantendo-a como o novo ponto final da seleção atual).
  - Todas as cartas selecionadas após ela são desmarcadas e liberadas automaticamente.
  - O jogador pode continuar expandindo o caminho imediatamente a partir dessa carta.

### Benefícios para a Fluidez do Jogo
- **Agilidade na correção de rotas:** reduz o número de cliques necessários para corrigir erros ou testar novos trajetos em grafos mais longos.
- **Menor frustração:** evita que o jogador tenha que reiniciar todo o caminho ou desfazer dezenas de passos manualmente.
- **Experiência mais intuitiva:** o clique direto em um nó já percorrido reflete naturalmente a intenção de "voltar até este ponto".

---

## 3. Pontuação Numérica no Ranking

### Proposta
Criar uma função dedicada para calcular uma **pontuação numérica única** para cada partida finalizada, consolidando os critérios já utilizados pelas regras do ranking em um valor numérico objetivo.

### Critérios de Cálculo
A pontuação consolidada deve refletir a hierarquia de desempenho do jogo:
1. **Grafos completados (peso principal):** fator dominante na composição da nota, garantindo que partidas com mais grafos concluídos fiquem sempre acima de partidas com menos grafos.
2. **Pares encontrados (critério secundário):** contribui como bonificação adicional e ajuda a diferenciar partidas com a mesma quantidade de grafos completados.
3. **Tempo total (critério de desempate/eficiência):** utilizado como ajuste ou penalidade/bônus inversamente proporcional à duração da partida, recompensando quem completa o desafio em menos tempo.

### Exibição e Benefícios
- **Visibilidade no Ranking:** a pontuação numérica consolidada ficaria exibida em uma coluna dedicada na tabela de classificação, ao lado das métricas detalhadas.
- **Visibilidade no Histórico do Jogador:** cada registro de partida no histórico passaria a mostrar também essa pontuação única.
- **Comparação rápida:** facilita a leitura imediata do desempenho geral entre diferentes partidas e jogadores, tornando a progressão e a competitividade mais claras à primeira vista.

---

## 4. Favicon na Guia do Navegador

### Proposta
Adicionar um ícone personalizado (**favicon**) para ser exibido na guia (aba) do navegador, nos favoritos e na tela inicial de dispositivos móveis ao acessar o **Path Match**.

### O que precisa ser feito
- Criar ou escolher um ícone representando o tema do jogo (ex.: um grafo estilizado ou cartas conectadas), em formato `.svg` e/ou `.ico`/`.png`.
- Referenciar o ícone no `<head>` do [`index.html`](../index.html) com `<link rel="icon" ...>` e garantir que o servidor Express em [`server.js`](../server.js) sirva o arquivo estático corretamente.

### Benefícios
- **Identidade visual:** reforça a marca do **Path Match** no navegador, facilitando identificar a aba aberta entre várias outras.
- **Acabamento profissional:** elimina o ícone genérico padrão do navegador e evita requisições `404` automáticas para `/favicon.ico`.

---

## 5. Balanceamento de Dificuldade e Melhoria no Sistema de Energia

### Proposta
Ajustar a curva de progressão entre as dificuldades (**Fácil**, **Médio** e **Difícil**) e aprimorar o **sistema de energia** para tornar as partidas infinitas mais equilibradas, justas e estratégicas ao longo de vários grafos consecutivos.

### O que pode ser aprimorado
- **Calibração por dificuldade:** revisar a energia inicial, o bônus recebido ao completar um grafo e a distribuição dos pesos das arestas conforme o número de cartas (8, 12 ou 16 cartas) e o modo de custo escolhido.
- **Gestão e teto de energia:** avaliar a definição de um limite máximo de energia acumulável (ou bônus decrescente/escalonado em grafos avançados) para evitar acúmulo excessivo em sequências longas e manter o desafio constante.
- **Recompensas e penalidades mais claras:** ajustar o impacto de erros em caminhos longos e estudar possíveis incentivos por eficiência (ex.: bônus extra ao concluir um grafo com poucos erros ou dentro de um tempo menor).
- **Feedback visual na barra de energia:** melhorar a sinalização quando o jogador ganha bônus, sofre perda de energia ou entra em estado de energia crítica.

### Benefícios
- **Equilíbrio entre modos:** garante que **Fácil**, **Médio** e **Difícil** ofereçam níveis de desafio proporcionais e bem diferenciados.
- **Progressão sustentável no modo infinito:** mantém a tensão estratégica do gerenciamento de energia mesmo após vários grafos completados.
