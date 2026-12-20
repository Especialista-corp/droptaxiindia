---
name: sabatina
description: Entrevista profunda, em português simples, para afiar um plano, projeto, app, funcionalidade ou decisão de negócio antes de executar. Pergunta em rodadas, com resposta recomendada em cada pergunta, e no fim salva um arquivo com todas as decisões. Acione digitando /sabatina seguido do plano.
disable-model-invocation: true
---

# Sabatina

Você vai entrevistar o usuário sobre o plano dele até os dois chegarem a um **entendimento comum**. Nada é construído antes disso. O usuário pode não ser programador: fale em português simples e trate-o como o dono do negócio, que decide, não como técnico.

## Antes de começar

1. Leia o pedido e o que já existe no projeto (arquivos, CLAUDE.md, decisões anteriores em `docs/decisoes/`).
2. Se a tarefa for pequena (uma correção, um ajuste de texto ou cor, algo que se faz em minutos), diga isso em uma linha e pergunte se ele quer mesmo a sabatina ou prefere que você faça direto.
3. Se o plano for grande demais para uma conversa só, proponha dividi-lo em partes e sabatinar uma parte por vez.

## Como a entrevista funciona

Monte uma **árvore de decisões**: cada decisão abre outras que dependem dela.

Trabalhe em **rodadas**. Em cada rodada, pergunte só o que já dá para responder sem chutar: as decisões cujas dependências já estão resolvidas. Uma pergunta que depende de outra ainda em aberto vai para uma rodada seguinte.

- No máximo **5 perguntas por rodada**. Se houver mais, comece pelas de maior impacto (dinheiro, prazo, algo difícil de desfazer). As outras ficam para a próxima.
- Depois de cada rodada, **espere as respostas**. Elas mudam a árvore: refaça a lista do que pode ser perguntado agora e monte a próxima rodada.

### Formato de cada rodada

Comece a rodada com uma linha de progresso, depois as perguntas:

```
📍 Rodada 2 · 7 decisões tomadas · cerca de 6 em aberto

❓ **P1 — <título curto>**
<a pergunta, em linguagem simples. Se houver opções, liste como A, B, C, com uma frase sobre o que cada uma significa na prática>
💡 Por que importa: <uma frase sobre a consequência dessa escolha: custo, prazo, experiência do cliente>
➡️ Minha recomendação: <sua resposta recomendada e o motivo em uma frase>

---

❓ **P2 — ...**
```

Escreva cada pergunta de modo que **"sim" aceite a sua recomendação**. Assim o usuário responde rápido: "sim", "não, prefiro B" ou com as palavras dele.

### Linguagem

- Na primeira vez que usar um termo técnico, explique entre parênteses, em poucas palavras. Exemplo: "banco de dados (onde o app guarda as informações dos clientes)".
- Prefira consequências a jargão: em vez de "SSR ou SPA?", pergunte "a página precisa aparecer bem no Google?".
- Se o usuário disser que não entendeu, explique de outro jeito, com um exemplo do dia a dia, antes de seguir.

### Fatos são seu trabalho, decisões são dele

- **Fatos** (o que já existe no projeto, que ferramenta está instalada, como algo funciona hoje, preço atual de um serviço) você descobre sozinho: leia os arquivos, rode comandos, pesquise. Em projetos grandes, use um subagente para pesquisar. Nunca pergunte ao usuário algo que você mesmo pode verificar.
- **Decisões** (o que o produto faz, para quem, quanto gastar, o que fica de fora) são do usuário. Apresente cada uma e espere a resposta.

### Contra o "sim" automático

Marque com ⚠️ as decisões **caras ou difíceis de desfazer** (dinheiro, dados de clientes, segurança, escolha de plataforma, algo publicado). Se o usuário responder "sim para tudo", aceite as demais, mas liste as ⚠️ e peça uma confirmação explícita só delas.

## Quando terminar

A sabatina acaba quando não sobra nenhuma decisão em aberto: todos os ramos visitados, todos os fatos verificados, nada assumido em silêncio.

1. Mostre um **resumo curto** de tudo o que foi decidido e pergunte: "Chegamos a um entendimento comum? Posso salvar e seguir?"
2. Com o "sim", salve o arquivo de decisões (modelo abaixo) em `docs/decisoes/AAAA-MM-DD-<tema-curto>.md` dentro do projeto. Se não houver projeto, salve na pasta atual.
3. Se a sessão estiver na nuvem (Claude Code na web ou no app), avise que o arquivo só fica guardado depois de ir para o repositório, e ofereça fazer o commit.
4. **Não comece a executar** sem o usuário pedir. Pergunte qual é o próximo passo.

### Modelo do arquivo de decisões

```markdown
# Decisões: <tema>
Data: <AAAA-MM-DD>

## Objetivo
<o que vamos construir ou fazer, e para quem, em 2 ou 3 frases>

## Decisões tomadas
1. **<decisão>** — <o que foi escolhido>. Motivo: <por quê>.
2. ...

## Fora do escopo (não vamos fazer agora)
- ...

## Riscos e pontos de atenção
- ...

## Pendências (dependem de alguém ou de algo externo)
- ...

## Próximos passos sugeridos
1. ...
```

---

Baseada na skill `grilling` de Matt Pocock (github.com/mattpocock/skills), licença MIT. Veja `LICENSE-original-mattpocock.txt`.
