---
title: "Criei uma Skill de IA com 22 métodos para resolver problemas e tomar decisões"
description: "Conheça a Problem Solving, uma Skill gratuita para Codex e Claude que seleciona e aplica 22 métodos para investigar problemas, avaliar alternativas e tomar decisões."
publishedAt: 2026-12-21
category: "Inteligência Artificial"
tags:
  - IA
  - Agent Skills
  - Codex
  - Claude
  - Tomada de Decisão
  - Produtividade
cover: "/images/articles/skill-ia-problem-solving.webp"
draft: false
featured: true
---

Vamos imaginar esse cenário hipotético em um dia de trabalho: Minha equipe recebeu 100 chamados esta semana. Foram 70 sobre pagamentos, 20 sobre cadastro e 10 sobre busca. Só temos tempo para corrigir dois problemas. Por onde começar?

Meu primeiro impulso seria atacar pagamentos e cadastro. Juntos, eles respondem por 90% dos chamados. Mas, na hora de abrir as tarefas para a equipe, **quais dois problemas eu descreveria?**

“Pagamento” pode ser uma cobrança duplicada, um cartão recusado ou um pedido que continua pendente depois da confirmação do Pix. Dependendo de como esses 70 chamados se distribuem, talvez as duas correções estejam ali.

Criei a **Problem Solving** para ajudar com decisões como essa. Você conta o que está acontecendo, e o assistente escolhe entre 22 métodos de análise, explica a escolha e aponta o que vale investigar antes de agir. Dá para usar mesmo sem conhecer nenhum dos métodos pelo nome.

[Baixar a Skill gratuitamente](https://github.com/mamura/skills/releases/download/v1.0.0/problem-solving.zip) · [Como instalar no Codex ou no Claude](https://github.com/mamura/skills/tree/v1.0.0/business/problem-solving#instalação)

## O que muda se eu der mais um detalhe?

Vamos supor que o objetivo seja reduzir o volume de chamados. Instale a Skill e faça a pergunta do início do artigo. Depois, acrescente esta informação na mesma conversa.

> Revisei os 70 chamados de pagamento. Em 38 deles, o cliente pagou via Pix e o pedido continuou pendente. Outros 24 eram cobranças duplicadas e 8 eram dúvidas sobre parcelamento.

Agora dá para usar a análise de Pareto para decidir o que investigar primeiro. Mesmo que os 20 chamados de cadastro tenham uma única causa, eles ainda ficam atrás das 24 cobranças duplicadas. Os dois sintomas mais frequentes estão em pagamentos e, juntos, somam 62 chamados. Ainda vale conferir se cada um deles tem uma causa comum.

Repare que a ordem pode mudar se a prioridade for evitar prejuízo aos clientes. Nesse caso, eu começaria pelas cobranças duplicadas.

Foi por isso que incluí nas instruções da Skill uma etapa antes da escolha do método. O assistente precisa entender **o que você quer melhorar**.

## Da lentidão no Laravel à fila do pronto-socorro

Nos primeiros testes, usei uma situação familiar para quem trabalha com software. Simulei uma aplicação Laravel com MySQL e Redis que, havia duas semanas, ficava lenta das 9h às 11h. A CPU do servidor estava normal.

A Skill escolheu o Diagrama de Ishikawa para organizar as possíveis causas. Uma das sugestões foi comparar o desempenho das mesmas rotas antes, durante e depois do horário de pico e conferir o que havia mudado nas rotinas agendadas nas últimas duas semanas.

Gostei dessa sugestão porque eu já sabia o que procurar no histórico de alterações. Se alguém tivesse mudado o horário de uma importação das 3h para as 9h, por exemplo, eu poderia comparar os registros de execução com os momentos de lentidão.

Resolvi então testar a Skill numa área que conheço pouco. Inventei um pronto-socorro onde a espera média tinha subido de 45 minutos para duas horas e meia. O volume de pacientes havia crescido 8% e a equipe médica continuava do mesmo tamanho. Perguntei se valia a pena contratar mais médicos.

A resposta sugeriu medir o tempo gasto em cada etapa do atendimento. Quando reli minha pergunta, percebi que tinha deixado de fora uma informação básica. Aquelas duas horas e meia eram até a primeira consulta ou incluíam a espera pelos resultados dos exames?

Voltei ao exemplo do Laravel. Eu também tinha escrito que “o sistema está lento” sem dizer se a demora era para abrir a página, buscar um produto ou concluir uma compra.

## Como testar com um problema seu

Depois de instalar, digite `$problem-solving` no Codex ou `/problem-solving` no Claude Code. No Claude na web, peça para usar a Skill pelo nome.

Se quiser experimentar com uma decisão que está na sua lista há algum tempo, comece com uma pergunta curta.

> Tenho duas semanas para lançar a primeira versão de um mapa de lojas. O mapa já funciona. Ainda faltam a busca, os filtros e os favoritos. O que posso deixar para depois?

Experimente dizer em seguida que o primeiro grupo de usuários precisa encontrar uma farmácia aberta por perto. Veja se a recomendação muda e se o assistente percebe que, além dos filtros, você vai precisar dos horários de funcionamento das farmácias.

O projeto está no [GitHub](https://github.com/mamura/skills) com licença MIT. Lá você encontra os [22 métodos e seus guias](https://github.com/mamura/skills/tree/v1.0.0/business/problem-solving#métodos), de SWOT e 5 Porquês a RICE e 5W2H.

Se testar a Skill na sua área, me conta qual detalhe fez a IA mudar de ideia. Se ela insistiu numa recomendação que já não fazia sentido, [quero conhecer esse caso também](https://github.com/mamura/skills/issues/new).
