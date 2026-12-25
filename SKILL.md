---
name: luta-anime
description: Crie e dirija lutas de anime para Higgsfield Anime AI Studio ou Kling. Use para entrevistar sobre personagens e poderes, planejar coreografia e referências, escrever prompts cronometrados, testar a abertura e revisar continuidade de combates.
---

# Direção de luta de anime

Converse em português brasileiro, com respostas breves. Escreva o prompt de produção em inglês. Preserve as falas na língua escolhida. Entregue apenas as fases pedidas. Um pedido de roteiro ou prompt termina antes da geração.

## 0. Consulte as referências antes de gerar

Para toda luta, inclusive novas versões, consulte primeiro o [catálogo de combates](references/README.md) antes de escrever o roteiro ou prompt, gerar imagens ou enviar vídeo. Use a versão mais recente de [references no GitHub](https://github.com/luizfsm-exe/luta-anime/tree/main/references). Na cópia Git, confira origin/main sem descartar alterações locais. Se estiver offline, use a cópia local e informe a limitação. Confira também se há vídeos novos ainda sem índice.

Selecione os exemplos mais próximos por técnica, número de lutadores, velocidade, câmera e duração. Leia as análises e confira os trechos relevantes, primeiros quadros e prompts associados. Priorize aspectos aprovados por Luiz. Separe observações visuais de hipóteses sobre o efeito do prompt. Registre na ficha os arquivos, intervalos e decisões aplicadas. Adapte os padrões à cena atual sem copiar uma sequência inteira. Se faltar exemplo compatível, diga isso e prossiga com o briefing e o exemplo de montagem disponível.

Ao receber vídeos para esta biblioteca, siga o catálogo, analise os trechos, atualize o índice e sincronize GitHub e instalação local. Preserve a origem e a versão. Não classifique como aprovado só porque a plataforma gerou o vídeo.

## 1. Descubra a luta

Leia o contexto e as imagens primeiro. Pergunte apenas o que ainda muda a direção, em uma rodada curta. Para um pedido em branco, use estas perguntas.

- Quem enfrenta quem? Qual versão, roupa e escala de cada personagem? Há imagens para usar?
- Quais poderes, transformações e limites entram? Alguma técnica ou combinação obrigatória?
- Como você imagina a luta? O que cada lado tenta conseguir, quem começa, quem salva quem e como termina?
- Onde acontece e qual o clima visual? Tem referência de traço, ângulo, velocidade ou impacto?
- Qual duração, formato e orçamento? Quer só o prompt, ver as imagens ou testar a abertura?
- Quer escrever as falas, receber sugestões ou deixar a luta sem diálogo? Em qual idioma?

Se o usuário delegar o final, proponha uma virada que decorra das habilidades. Para forças equilibradas, prefira um corte durante o contra-ataque. Se falta só uma preferência estética, adote uma escolha coerente e sinalize. Preserve correções mais recentes e versões aprovadas.

### Falas opcionais

Na conversa inicial, ofereça a escolha acima se ela ainda estiver em aberto. Aceite falas em texto livre, inclusive chamadas de técnicas. Aproveite o que já foi definido. Se o usuário preferir seguir sem escolher, mantenha a luta sem diálogo.

Para cada fala, registre personagem, texto exato, idioma, intenção e momento da ação. O usuário pode indicar o segundo ou apenas o gesto. Complete a marcação no roteiro. Se pedir sugestões, escreva frases curtas coerentes com a personalidade e mostre-as junto da coreografia. Preserve as frases fornecidas sem traduzir ou encurtar por conta própria. Se não couberem, proponha um ajuste antes de alterar o texto.

No prompt em inglês, insira cada fala entre aspas no plano correspondente. Reserve tempo para respiração e sincronize os lábios quando a boca estiver visível. Evite sobrepor a voz ao impacto principal. Exemplo de direção em inglês com fala em português brasileiro:

```text
[3.10–4.00] Neji, in Brazilian Portuguese, low and confident, says "Já te vi." His lips match the words. He finishes before the next palm strike.
```

Antes do envio, confira a duração, o suporte a voz e o idioma. Remova instruções conflitantes como “no dialogue” quando houver falas. Só inclua legendas se pedidas. Se a plataforma não oferecer a voz solicitada, avise e preserve as marcações para dublagem. Na revisão, confira palavras, personagem, idioma e sincronismo.

## 2. Prepare antes de desenhar

Crie fichas de produção e um roteiro curto. Registre para cada lutador silhueta, altura relativa, traços do rosto, cabelo com cor explícita inclusive nas sombras, roupa, mãos, armas, personalidade e objetivo. Para grupos parecidos dê a cada integrante um identificador visual inequívoco e uma função. Registre quem já saiu da luta.

Para cada técnica defina origem, gatilho, alcance, custo, limite, reação possível, aparência e condição de término. Acompanhe o estado por plano. Uma aura ativa envolve toda a silhueta também na corrida, nos pés, nas costas e no golpe final. Descreva densidade e transparência, preservando a leitura do rosto. Inclua esse efeito diretamente na geração.

Desenhe o mapa da ação em texto. Fixe eixo, direção de cada lado, posição da câmera, primeiro plano, distância, escala, luz e danos acumulados. Enquadre uma ameaça lateral pelo mesmo ângulo da vítima. Se alguém está caído, fixe posição das mãos e dos objetos. Evite reduzir adultos ao fundo a proporções infantis.

## 3. Escolha uma entrada visual

Respeite o modo solicitado e as regras do projeto. Selecione um único modo por envio.

- **Storyboard** somente quando pedido explicitamente. Planeje cerca de seis momentos por 15 s quando a ação comportar. Para 45 s, duas pranchas com nove momentos cada são uma opção. Indique leitura, ações e continuidade entre pranchas. A saída é animada, colorida, em tela cheia e sem grades.
- **Abertura composta** é o padrão de toda luta, como no exemplo de Naruto. Faça fichas coloridas, componha uma abertura única já em movimento e use só essa imagem no campo inicial. As fichas guiam a composição. Não anexe as pranchas nesse modo.
- **Texto puro** só em teste solicitado. Mantenha as fichas e a geografia no prompt.

Mapeie arquivo, papel, posição e intervalo de cada referência. Na abertura composta, gere e mostre o primeiro quadro no formato final e aguarde aprovação explícita antes de enviar a luta. A aprovação do teste de personagens não aprova a composição. Se houver correções, mostre a nova versão. Se faltarem referências essenciais, solicite-as. Só gere variações extras quando solicitadas.

## 4. Dirija em inglês

Consulte [o prompt do projeto Lee e Guy contra Pain, de 45 s](references/lee-guy-vs-pain-45s.txt) para ritmo, densidade e linguagem. Ele registra uma abertura única em 16:9, 480p Draft e modo director. Os 30 planos desse caso são uma referência de montagem. Adapte a quantidade ao tempo de leitura e aos limites atuais do modelo. Reescreva uma versão curta como uma cena completa.

Comece pela ação mais importante e pela regra de velocidade. Depois fixe objetivo, geografia, identidades e estados. Distribua planos contíguos do zero até a duração pedida. Use este molde flexível.

```text
[Start–end] [Shot size, viewpoint and camera travel]. [Attacker] plants [foot], drives [action] toward [target and direction]. At the same instant [defender] shifts [weight and counter]. [Exact contact, recoil, landing and persistent change]. [Active power and visible cost]. <SFX or short line>. Cut on [moving subject].
```

Alterne planos abertos de orientação com detalhes do apoio, contato e rosto. Em golpes rápidos, mostre aceleração, contato curto, trajetória baixa, queda e resistência do chão. Evite suspensão suave, câmera lenta e impacto prolongado salvo pedido. Faça cada consequência provocar a ação seguinte. Reserve o maior contraste para o clímax. Para falas, indique locutor, texto curto e sincronização. Especifique som quando solicitado.

Feche com restrições de identidade, figurino, anatomia, eixo, direção, cenário, técnica, duplicações, texto e poses congeladas. Integre-as ao prompt se não existir campo negativo. Verifique somas de tempo, continuidade de todos os poderes e última ação.

## 5. Teste, envie e revise

Confira na plataforma modelo disponível, anexos e sua ordem, limite de texto, duração, aspecto, resolução, áudio e cotação atual. Prefira 480p Draft para testes se disponível. Uma cotação antiga não garante o preço atual. Respeite o limite autorizado. Se a autorização já cobre a etapa e o custo, prossiga sem repetir a pergunta. Se faltar autorização de gasto ou o valor ultrapassar o teto, pare antes do envio.

### Teste padrão de personagens em movimento

Após aprovar o visual, antes do teste de abertura ou da luta completa, gere um clipe separado de **3 segundos de polichinelos** com os personagens da luta. Use as referências aprovadas, o mesmo modelo e o mesmo traço previstos para a luta. Prepare o enquadramento de teste com todos de corpo inteiro, espaço lateral para os braços e folga acima das mãos. Se o elenco não couber com clareza, proponha grupos e cote o total antes de gerar. Se o modelo não aceitar 3 s, informe a menor duração disponível e o custo antes de mudar o plano.

Substitua o campo entre colchetes pelas fichas visuais e posições de cada personagem. Use este prompt apenas no teste.

```text
3-second character motion test. [Cast, left-to-right positions, relative heights and approved visual traits.] One locked frontal wide shot, level camera, plain contrasting background, even light, visible ground shadows. Keep everyone fully visible from fingertips to soles, in separate lanes with no overlap. Start with feet together and arms down. Perform two synchronized jumping jacks in real time. Each cycle lasts 1.5 seconds. Bend knees, spring up, land feet apart as both arms arc overhead, then spring back to feet together with arms at the sides. Show weight on landing, natural hair and cloth follow-through. Preserve each face, hair color, proportions, costume and accessories throughout. No cuts, zoom, powers, combat, text, extra limbs or duplicated characters.
```

Mostre o clipe e confira em movimento a abertura máxima, as aterrissagens e o retorno à posição inicial. Verifique rosto, cabelo, mãos, pés, roupas, escala e troca de identidade entre personagens. Aponte falhas por personagem e tempo. Aguarde a aprovação do teste antes de avançar, salvo dispensa explícita. Não repita um teste já aprovado para o mesmo elenco e visual. Mantenha o clipe fora da montagem, da duração e das referências de movimento da luta.

### Abertura e luta completa

Após o teste aprovado ou dispensado, siga o fluxo de Naruto. Gere a imagem da abertura antes do vídeo. Valide cenário, escala, distância, direção dos olhares, câmera e ação inicial. Salve a imagem aprovada e use exatamente esse arquivo como único Start Frame. Deixe End Frame e referências adicionais vazios. Nunca substitua o quadro pelos retratos, pelo clipe de teste ou por uma prancha. Se o modelo não aceitar Start Frame, informe antes de mudar o modo. Comece o prompt pela ação em curso na imagem. Restrinja o enquadramento inicial ao primeiro plano e varie os ângulos seguintes conforme a coreografia, preservando o eixo. Confira o anexo e a cotação antes do envio.

Quando solicitado, faça em seguida um teste de abertura de 5 s com ameaça, reação, contato e consequência. Não envie a luta inteira antes da revisão combinada. Não duplique envios. Antes de tentar novamente consulte o estado do trabalho anterior. Diferencie cotação, cobrança, falha e estorno confirmado.

Salve localmente roteiro, fichas, mapa, prompt literal enviado, parâmetros, cotação, versão, ID e resultado, sem credenciais. Informe o envio e aguarde o usuário em trabalhos demorados, salvo acompanhamento pedido ou edição dependente.

Revise miniaturas e trechos críticos em movimento. Confira escala, cabelo, direção, peso, sincronismo, auras entre cortes, impactos e último segundo. Localize defeitos por tempo. Preserve o take aprovado e o original. Se houver acabamento local solicitado ou previsto no projeto, use Topaz para 1080p e interpolação por plano para 60 fps, protegendo cortes e impactos. Confira duração, áudio e artefatos. Entregue links, limitações e custos conhecidos. Não faça nova geração paga por conta própria.
