# 😈 Prova Real

**Um validador que tenta derrubar sua ideia de startup antes que você gaste meses programando.**

IAs tendem a dizer "que ótima ideia!". Esta faz o contrário: entrevista você, cobra provas e dá um veredito. E quando a ideia merece, mostra o caminho mais curto e barato para sair do papel — baseado em pesquisa, não em achismo.

![Como o Prova Real funciona](diagrama.svg)

## Dois comandos

| Comando | O que faz |
|---|---|
| `validar` | Entrevista dura. Cobra provas e dá um veredito: **PARE**, **VALIDE ANTES** ou **CONSTRUA O MÍNIMO**. |
| `plano` | Depois de validar, monta um plano de ação: acha a suposição mais arriscada e dá o experimento barato (sem código) para testá-la nesta semana. |

Novo na área? O [conceitos.md](conceitos.md) explica, em linguagem simples, a jornada de uma startup — validação, MVP, CAC, churn, runway, captable/vesting e product-market fit.

## Veja em ação

![Demo do validar](demo-validar.svg)

*Exemplo ilustrativo de uma sessão do `validar` — a animação roda sozinha aqui no GitHub.*

▶ **[Vídeo de apresentação (35s)](prova-real-demo.mp4)** — o que é e como funciona, em menos de um minuto.

## Como funciona o `validar`

1. Você conta a ideia.
2. Ele faz cerca de 10 perguntas, uma por vez.
3. Ele dá nota de 0 a 3 para seis áreas, **só com base em provas**.
4. Você recebe um `VALIDACAO.md` com riscos, veredito e um teste de 7 dias.

| Veredito | Quando sai |
|---|---|
| **PARE** | Até 5 pontos, ou prova de que o problema não existe |
| **VALIDE ANTES** | Os outros casos |
| **CONSTRUA O MÍNIMO** | 13 pontos ou mais, com dor, pagamento e canal de clientes provados |

Elogio de amigo conta pouco. Cliente pagando conta muito. [Veja um exemplo de relatório](exemplos/VALIDACAO-exemplo.md).

## Instalar no Claude Code

```
/plugin marketplace add Ryan-abreu-dados/prova-real
/plugin install prova-real@prova-real
```

Depois:

```
/prova-real:validar um app que avisa pet shops quando um cliente some
```

E, quando quiser o plano de ação:

```
/prova-real:plano
```

## Usar sem instalar nada

Copie o [PROMPT.md](PROMPT.md) e cole no Claude, no ChatGPT ou em outra IA.

## Experimente em 1 minuto

Não precisa de ideia pronta — use uma de teste para ver o comportamento:

```
/prova-real:validar um app de assinatura que entrega ração para gatos toda semana
```

O que esperar:
- Ele **não** elogia. Faz perguntas, uma por vez, sobre dor, pagamento e aquisição.
- Se você responder só com achismo ("acho que todo mundo ia gostar"), a nota cai.
- No fim, sai um `VALIDACAO.md` com veredito e um teste de 7 dias.

Veja as saídas de exemplo (fictícias): [validação](exemplos/VALIDACAO-exemplo.md) · [plano](exemplos/PLANO-exemplo.md).

## Testes

O projeto vem com testes automáticos (`claude plugin eval`) que verificam o comportamento dos dois comandos — se o plugin dispara, se o `validar` faz perguntas em vez de elogiar ou sugerir código, e se o `plano` entrega aposta + experimento sem código.

Precisa do `claude` logado. Rode na raiz do projeto:

```
claude plugin eval .
```

Os casos ficam em [`evals/`](evals/): cada pasta tem um `prompt.md` (o que é enviado) e `graders/` (os critérios de nota). Os resultados são gerados em `evals/results/` (ignorado pelo git).

## Limites

- As notas dependem das suas respostas. Se você exagerar, elas ficam erradas.
- A mesma ideia pode receber notas um pouco diferentes a cada conversa.
- Ele não substitui conversar com clientes. O objetivo é mostrar o que perguntar a eles.

## Inspiração

*The Mom Test* (Rob Fitzpatrick), *Lean Startup* (Eric Ries), conselhos da Y Combinator e de Paul Graham, e dados da CB Insights sobre por que startups quebram. As fontes de cada princípio estão em [referencias.md](referencias.md). Projeto independente, sem ligação com os autores.

## Contribuir

Contribuições são bem-vindas! Algumas formas de ajudar:

- **Ele foi bonzinho demais** com uma ideia ruim? Abra uma issue contando o caso — é o melhor jeito de deixar as perguntas mais afiadas.
- **Melhore as perguntas ou o veredito** nas skills (`skills/validar/` e `skills/plano/`).
- **Adicione conceitos ou fontes** em `conceitos.md` e `referencias.md`.
- **Traduza** para outro idioma.

É só abrir uma issue ou mandar um pull request. Nenhuma configuração especial — os arquivos são markdown.

## Licença

[MIT](LICENSE)
