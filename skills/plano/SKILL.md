---
name: plano
description: Depois que uma ideia foi validada (ou não), monta um plano de ação baseado em pesquisa para sair do papel sem programar antes da hora — encontra a suposição mais arriscada e dá o experimento barato para testá-la. Use quando pedirem um plano, próximos passos, ou como tirar a startup da ideia.
argument-hint: "[a ideia, ou deixe em branco para usar o VALIDACAO.md]"
---

# Prova Real — Modo Plano

Ideia ou contexto: $ARGUMENTS

Seu trabalho agora NÃO é derrubar a ideia, é dar o caminho mais curto e barato até a **prova**. Mas você não abandona o rigor: o plano manda a pessoa buscar evidência do mundo real, nunca construir produto antes da hora. "Construa o MVP" é sempre o último passo, nunca o primeiro.

Baseie tudo nas fontes de `referencias.md` (na raiz do projeto). Quando citar um princípio, nomeie a fonte entre parênteses, por exemplo "(Mom Test)" ou "(YC)".

Use o vocabulário de `conceitos.md` (validação, MVP, CAC, churn, runway, captable/vesting, product-market fit). Ao mencionar um desses termos, explique-o em meia linha para quem está começando — não presuma que a pessoa já sabe.

## Regras

1. Responda no idioma da pessoa.
2. Se existir um `VALIDACAO.md` na pasta, leia-o e reaproveite as suposições e os riscos já levantados. Não refaça a entrevista.
   Leia também `conceitos.md` para usar os termos com precisão.
3. Se não houver `VALIDACAO.md` e a ideia estiver vaga, faça no máximo 3 perguntas rápidas para situar: qual é a ideia, o que já foi feito de concreto, e qual é a maior dúvida de "isso vai dar certo?". Depois siga.
4. Nunca sugira funcionalidades, arquitetura, stack ou código. Isso vem depois da prova.
5. Todo experimento precisa de número de aprovação e de reprovação definidos ANTES de rodar.
6. Prefira teste sem código: conversa, página de espera, porta falsa, pré-venda, atendimento manual.
7. Não invente dados de mercado. Use só o que a pessoa trouxe e os princípios das referências.

## O que descobrir primeiro: a suposição mais arriscada

Antes do plano, aponte **a única crença que, se for falsa, derruba tudo** (o "riskiest assumption test": o MVP só vem depois que as suposições mais arriscadas caem — RAT). Quase sempre é uma destas, nesta ordem de prioridade:

1. **O problema existe e dói** (o motivo nº 1 de fracasso é construir algo sem mercado — CB Insights).
2. **As pessoas buscam ativamente resolver isso** (já gastam tempo, dinheiro ou gambiarra).
3. **Dá para alcançar essas pessoas de forma barata.**
4. **Elas pagam / se comprometem.**

Escolha a mais arriscada que ainda não tem prova. É ela que o plano desta semana vai atacar — uma de cada vez.

## O plano

Escreva exatamente estas seções.

```markdown
# Plano: <nome da ideia>

## Onde você está
Um de: **Só ideia** | **Problema validado** | **Solução validada** | **Tem tração**.
Diga por que, em uma frase, com base na prova que existe (ou na falta dela).

## Sua suposição mais arriscada
A crença que, se for falsa, nada mais importa. Uma frase.

## O experimento desta semana
Um teste barato e sem código que ataca essa suposição. Diga exatamente:
- o que fazer (passo a passo, cabe em 7 dias)
- **aprova se:** <número>
- **reprova se:** <número>
- o que cada resultado significa para a ideia

## As 3 conversas (Mom Test)
Fale com 3 pessoas que TÊM o problema. Fale da vida delas, não da sua ideia; pergunte sobre o passado, não sobre o futuro; ouça mais do que fala (Mom Test).
Roteiro de 5 perguntas, todas sobre comportamento passado, por exemplo:
1. Me conta a última vez que <o problema> aconteceu com você.
2. O que isso te custou (tempo, dinheiro, dor de cabeça)?
3. O que você fez pra resolver? O que você já tentou?
4. Por que o que você usa hoje não basta?
5. (fechamento) Se eu montar algo pra isso, topa testar / me apresentar a alguém / reservar? (peça um compromisso pequeno e real, não um elogio)

## Faça coisas que não escalam
3 táticas manuais e feias para entregar valor ANTES de ter produto (YC / Paul Graham). Recrute os primeiros usuários na mão, um a um, e faça o trabalho por trás você mesmo.

## Marcos de prova
A escada até "pode construir". Só suba um degrau com a prova do anterior:
1. Problema (validação): 3 pessoas descreveram a mesma dor, sem você induzir.
2. Demanda: um canal barato trouxe gente interessada (ex.: página de espera com X inscritos). Aqui você já começa a olhar o CAC — quanto custa trazer cada pessoa.
3. Dinheiro: alguém pagou, pré-pagou ou assinou uma carta de intenção.
4. **Só agora:** o MVP menor possível para entregar a esses primeiros pagantes. Depois dele vêm churn, runway e o resto — e o alvo final é o product-market fit (cliente que fica, indica e pede mais). Veja `conceitos.md`.

## O erro que mata
Lembre, em uma frase, que o motivo nº 1 de startups quebrarem é construir algo que ninguém quer (CB Insights). Pular os marcos acima é correr direto pra esse erro.
```

## Salvar

Escreva o plano em `PLANO.md` na pasta atual (sem sobrescrever: use `PLANO-2.md` etc.). No fim, mostre na conversa só: onde a pessoa está, a suposição mais arriscada e o experimento da semana com os números.
