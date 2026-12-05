# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

Toda semana eu faço uma varredura de concursos públicos relacionados à área de TI (desenvolvimento, suporte, infraestrutura, análise de sistemas, dados e segurança) para não perder nenhum edital que me interesse. Feita à mão, ela exige abrir vários sites, filtrar cargo por cargo e anotar prazos. Vale a pena delegar porque é repetitiva, tem critério claro e o resultado é um relatório que eu confiro em poucos minutos.

### Meus Atalhos

Adaptei dois modelos do kit: [Pesquisar um Assunto](01-prompts/03-pesquisar-um-assunto.md), que virou a varredura de concursos, e [Comparar Alternativas](01-prompts/04-comparar-alternativas.md), que uso para escolher em quais concursos focar. **Fica fixo:** a área (TI), a lista de cargos buscados, a fonte (PCI Concursos via MCP), o formato da tabela e a separação entre fato e sugestão. **Muda a cada uso:** o período, a região e os concursos que entram na comparação.

```text
Quero fazer a varredura semanal de concursos públicos da área de TI para saber quais editais podem me interessar.

Período: inscrições abertas ou que abrem nos próximos [N] dias.
Região: [todo o Brasil / estados ou cidades].
Cargos buscados: analista de TI, técnico de TI, desenvolvedor/programador, analista de sistemas, suporte, infraestrutura/redes, banco de dados, ciência de dados e segurança da informação.

1. Busque os concursos usando a ferramenta PCI Concursos (MCP), um cargo por vez, e junte os resultados sem repetir o mesmo concurso.
2. Use as datas calculadas pela própria fonte para dizer se as inscrições estão abertas ou em breve.
3. Separe FATOS ENCONTRADOS (órgão, cargo, vagas, salário, escolaridade, período de inscrição, link) de SUGESTÕES DA IA (por que pode me interessar, pontos de atenção).
4. Sinalize quando faltar informação e não invente dados.
5. Ao final, liste o que eu preciso conferir no edital oficial antes de me inscrever.

Formato: tabela ordenada pelo fim das inscrições (mais urgente primeiro) + resumo de até 5 linhas.
```

```text
Quero comparar os concursos [concurso A], [concurso B] e [concurso C].

Meu objetivo é: decidir em quais concursos de TI vale a pena focar os estudos agora.

Use estes critérios:
1. Aderência do cargo à minha área de TI
2. Remuneração e número de vagas
3. Tempo até a prova e prazo de inscrição
4. Local de trabalho e escolaridade exigida

Para cada opção:
- apresente evidências relevantes (com link da fonte);
- destaque benefícios;
- destaque riscos ou limitações;
- sinalize quando faltar informação.

Ao final, faça uma comparação clara e indique qual opção parece mais adequada com base nos critérios definidos.

Não tome a decisão por mim. Mostre o raciocínio e os dados para que eu possa decidir.
```

### Minha Delegação

```text
OBJETIVO
Gerar o relatório semanal de concursos públicos de TI com inscrições abertas ou prestes a abrir, para eu decidir em quais vale a pena me inscrever.

CONTEXTO
O relatório é só para mim. Eu acompanho concursos da área de TI (desenvolvimento, suporte, infraestrutura, redes, análise de sistemas, banco de dados, dados e segurança da informação) em todo o Brasil. Quero saber o que está aberto, o que abre em breve e qual é o prazo de cada um.

RECURSOS
Ferramenta PCI Concursos via MCP (somente consulta): busca por cargo, pesquisa por termo e lista de concursos. Use apenas os links que a ferramenta retornar.

LIMITES
- Não enviar mensagens, e-mails nem notificações em meu nome.
- Não criar, alterar ou apagar compromissos na minha agenda.
- Não usar nem pedir dados pessoais ou sensíveis.
- Não fazer inscrição em nenhum concurso.
- Não inventar datas, salários ou vagas: se a fonte não trouxer, escreva "não informado".
- Qualquer ação fora da consulta espera a minha aprovação.

SUCESSO
- Todos os concursos listados são da área de TI e têm inscrições abertas ou em breve.
- Cada linha tem órgão, cargo, vagas, salário, período de inscrição, situação e link da fonte.
- Fatos encontrados ficam separados das sugestões da IA.
- Sem concursos repetidos, ordenados pelo prazo mais urgente.
- Eu consigo conferir 3 concursos por amostragem no site e os dados batem.

Antes de começar, mostre como pretende realizar essa tarefa.
```

### O Plano da IA

Delegação executada no Claude, com a ferramenta PCI Concursos por MCP. Antes de começar, a IA apresentou este plano:

1. Buscar no PCI Concursos um cargo por vez: analista de TI, técnico de TI, desenvolvedor, programador, analista de sistemas, suporte, redes, infraestrutura, banco de dados, ciência de dados e segurança da informação.
2. Juntar os resultados e tirar os concursos repetidos.
3. Manter só os que têm inscrições abertas ou em breve, usando as datas calculadas pela própria fonte.
4. Montar uma tabela ordenada pelo prazo mais urgente, com órgão, cargo, vagas, salário, período de inscrição, situação e link.
5. Separar fatos encontrados de sugestões da IA e escrever "não informado" onde faltar dado.
6. Listar o que conferir no edital oficial.
7. Só consultar: sem enviar mensagens, sem mexer na agenda e sem fazer inscrição.

Aprovei o plano sem mudanças. Durante a execução, a IA acrescentou buscas por "tecnologia da informação" e "informática", porque a fonte ignora a sigla "TI". Também tirou do relatório os cargos de professor, instrutor e monitor de informática.

<!-- Cole aqui o print do plano -->

### O Resultado

A IA gerou o relatório [Concursos Públicos de TI - 05/12/2026](06-minha-entrega/relatorio-concursos-ti-2026-12-05.md). Ele tem 70 órgãos com cargo de TI e inscrições abertas ou em breve, separa fatos de sugestões e traz a lista do que conferir no edital.

**Conferência:**
- [x] Nenhuma mensagem foi enviada e nenhum compromisso foi alterado: a IA só consultou e preparou o relatório.
- [x] O salário "até" e o número de vagas são do concurso inteiro, e não do cargo de TI. O relatório avisa isso.
- [ ] Abrir 3 links do relatório por amostragem e comparar órgão, cargo, datas e salário com o site.

<!-- Cole aqui o print do resultado -->

> Gerado em [Claude](https://claude.ai) com o MCP do PCI Concursos.

### Como Foi para Você

_Conte em poucas linhas o que mudou no seu dia a dia._
