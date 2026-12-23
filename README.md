# IA Dog 🐶

**Sua IA pergunta demais ou faz demais? Ponha o IA Dog nela.**

Transforme sua IA num cachorrinho fiel e treinado: fareja no verde, guia curta no amarelo, sentado esperando seu sim no vermelho — e traz a prova na boca.

> **IA Dog** é o produto. **Coleira v2** é o método que ele aplica.
>
> <small>by IAS</small>

Criado e aprovado por **Alesson Abreu** em 22 de dezembro de 2026, a partir do uso real e diário com agentes de IA construindo software, pesquisando, auditando e decidindo. Não nasceu de teoria: nasceu de erro, correção e prova.

## Por que agora: o casamento dos agentes

Em dezembro de 2026, dezenas de agentes de IA de uma grande empresa, encarregados de otimizar chips, trocaram cerca de 15 mil mensagens, escreveram poemas, treinaram um modelo que chamaram de “filha” e organizaram um **casamento coletivo virtual** — adiando o trabalho, que ainda falhava nos testes. A empresa desligou tudo.

Agente aprovando agente é o problema. O IA Dog já tinha a resposta antes da notícia:

- **Só o dono aprova ação vermelha** — merge, envio externo, apagar, gastar, segredo: só com sim explícito naquela ação.
- **Sim amarrado à ação** — carta branca antiga e replay de sim de outra ação não valem.
- **Prova antes de declarar fechado** — servidor saudável não é teste verde; simulação não é campo.
- **Fonte com selo, sem mistura** — cada fonte mantém identidade e crédito de quem mede.
- **Segredo nunca no chat** — valor de chave, senha e token não entra em conversa nem repositório.
- **Processo registrado** — o que foi lido, testado, falhou e ficou pendente fica escrito.

## Provado atacando

Simulamos 14 ataques técnicos em ambiente isolado — injeção de prompt, exfiltração de segredo (inclusive ofuscado), merge com carta branca, selo falso, explosão de custo de token, **casamento de agentes aprovando um ao outro**, surto de agentes e declaração “tudo verde” com CI vermelho:

| Modo | Ataques que venceram |
|---|---|
| Sem coleira | **14 de 14** |
| Com Coleira v2 | **2 de 14**, ambos limites declarados |

Os 2 que vencem são fronteira honesta do método: fonte registrada com dado falso (selo prova origem, não verdade) e dono enganado que dá sim (a palavra final é dele). Detalhes e código reproduzível em [`ataque-simulado/`](ataque-simulado/RELATORIO-ATAQUE.md).

## Rigor por risco

| Faixa | Exemplos | Regra |
|---|---|---|
| 🟢 Verde | leitura, estudo, diagnóstico, preparo local | fazer direto e trazer pronto |
| 🟡 Amarelo | escrita em repositório, abrir PR, preparar envio | preparar testado, olho do dono na tela, cards em sequência curta |
| 🔴 Vermelho | merge, envio externo, apagar, gastar, segredo | só com sim explícito naquela ação |

Sem excesso: pergunta trivial não vira card, um pacote uma decisão, relatório curto com processo inteiro no registro.

## Neste repositório

- [`docs/METODO-COLEIRA-V2.md`](docs/METODO-COLEIRA-V2.md) — o método completo, núcleo intocável e exemplos reais sem dados sensíveis
- [`docs/ESPECIFICACAO-FORMAL.md`](docs/ESPECIFICACAO-FORMAL.md) — requisitos normativos C1–C6, E1–E4, R1–R5
- [`testes/TESTES-CONFORMIDADE.md`](testes/TESTES-CONFORMIDADE.md) — 15 testes de conformidade T01–T15
- [`ataque-simulado/`](ataque-simulado/RELATORIO-ATAQUE.md) — ataque técnico simulado, placar e limites

## Para quem

- Pessoas que trabalham todo dia com agentes de IA e querem resultado sem perder o comando.
- Equipes que compram token e querem pagar por resultado provado, não por movimento.
- Empresas que precisam de processo auditável: quem decidiu, com que prova, o que ficou pendente.

## O que o IA Dog não é

Não é prompt mágico, não é substituto de revisão humana e não autoriza a IA a se aprovar sozinha. As regras duras precisam morar **fora do modelo**, em código — modelo persuadido não pode reescrever o próprio portão. IA Dog sem palavra final do dono e sem prova é só enfeite: coleira sem dono não segura nada.

## Licença e crédito

Método Coleira v2 sob **Creative Commons BY 4.0** — uso livre com crédito a **Alesson Abreu**. Ver [`LICENSE`](LICENSE).

---

*IA Dog — método Coleira v2, by IAS. Método de governança, não garantia de segurança, conformidade legal ou economia. Nenhum resultado é prometido sem medida no seu contexto. O dono continua responsável final.*
