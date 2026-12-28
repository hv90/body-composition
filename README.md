# Composicao corporal em graficos

Dezenove laudos de bioimpedancia da balanca que acompanha a serie desde julho, de
23/07/2026 a 28/12/2026, mais quatro de uma segunda balanca que entrou em 25/09,
virados em uma pagina de graficos ECharts. Mobile-first: tudo foi desenhado para 375 px de largura
primeiro, e o desktop apenas se acomoda.

## O que a pagina conta

| # | Secao | O grafico |
|---|---|---|
| 1 | Abertura | Halteres: inicio e fim de peso, gordura e massa magra |
| 2 | Composicao | Areas empilhadas gordura + massa magra = peso, no tempo |
| 3 | Semana a semana | Barras divergentes por intervalo, com a balanca como losango |
| 4 | Quando a balanca quase nao se mexe | Cada intervalo de menos de 500 g, lado a lado |
| 5 | Mapa do corpo | Grafo em forma de corpo, com data deslizante e troca gordura/musculo |
| 6 | Por dentro | Ponteiro de gordura visceral + pontuacao e idade corporal |
| 7 | A rota | IMC sobre as faixas de classificacao + caminho ate a meta de 60 kg |
| 8 | Duas balancas | Barras lado a lado no mesmo dia + a gordura de cada aparelho no tempo |
| 9 | 31 de julho | A medicao com altura errada, e o que dela foi aproveitado |
| 10 | Sinais brutos | Mapa de calor das impedancias, normalizado por segmento |

## Quando a balanca quase nao se mexe

O eixo da pagina. Quatro vezes ate agora a balanca andou menos de meio quilo, e nao
pelo mesmo motivo:

- **06 → 13 de agosto, −0,4 kg.** Gordura −1,3 kg, musculo **+0,9 kg**. Um compensou o outro.
- **28 de agosto → 3 de setembro, −0,3 kg.** Gordura **0,0 kg**, musculo **−0,3 kg**.
- **08 → 15 de outubro, +0,3 kg.** Gordura **0,0 kg**, musculo **+0,2 kg**. A balanca
  subiu e nada do que entrou era gordura.
- **15 → 23 de outubro, −0,1 kg.** Gordura **−0,3 kg**, musculo **0,0 kg**. Os 100
  gramas que a balanca marcou eram gordura, e a massa magra subiu 0,2 kg.
- **20 de novembro → 10 de dezembro, +0,1 kg.** Gordura **−0,1 kg**, musculo
  **+0,1 kg**. Os tres andaram 0,1, que e a menor casa que o laudo imprime.
- **21 → 28 de dezembro, +0,1 kg.** Gordura **+0,5 kg**, musculo **−0,4 kg**. O
  espelho do primeiro: mesmo peso, composicao pior.

`src/lib/derivar.js` marca esses intervalos sozinho (`quaseParada`, `|dPeso| < 0.5`),
sem lista fixa, e o titulo da secao conta quantos sao. O texto de cada painel e
escrito a mao para os intervalos que ja aconteceram; um intervalo novo cai em
`narrativaDerivada()`, montada a partir dos proprios numeros. Antes dessa funcao,
um terceiro quase-parado deixava a pagina inteira em branco, porque o objeto de
narrativas so conhecia dois.

**0,1 kg e a menor casa que o laudo imprime**, e a derivacao agora sabe disso. No
quinto quase-parado (20/11 → 10/12) peso, gordura e musculo andaram 0,1 cada um, e
o titulo que sairia era "Trocou gordura por musculo" — ler ruido como noticia.
Quando os tres estao dentro de 0,1, o titulo passa a dizer que nada se mexeu alem
da casa decimal.

O sexto (21 → 28/12) descobriu um ramo que faltava: gordura SUBINDO com musculo
caindo, que e o espelho exato do primeiro painel. A derivacao caia no fundo do poco
("A balanca quase nao se mexeu", que so repete o titulo da secao) e agora diz
"Trocou musculo por gordura".

O quarto (15 → 23/10) foi o primeiro a cair na derivacao, e ela segurou: a pagina
renderizou inteira. O texto que saiu dela era correto e fraco ("A balanca quase nao
se mexeu", que so repete o titulo da secao), entao o intervalo ganhou o seu texto a
mao e a derivacao ganhou o ramo que faltava, para o caso de a gordura cair com o
musculo exatamente parado.

## A gordura parada

`GORDURA_PARADA` em `src/lib/derivar.js` conta quantas medicoes validas no fim da
serie repetem o mesmo valor de gordura, e o que o peso e o musculo fizeram nesse
intervalo. Em 11/09 eram **3 medicoes** paradas em 26,3 kg desde 28/08: a balanca
caiu 0,9 kg e o musculo caiu 0,9 kg, entao o percentual de gordura SUBIU enquanto
ela emagrecia.

Em 25/09 a gordura voltou a se mexer, `medicoes` virou 1, o aviso sumiu e o titulo
da abertura trocou sozinho. Em 15/10 ela parou de novo, nos mesmos 24,0 kg de 08/10,
e o aviso voltou. Em 23/10 andou outra vez (23,7 kg) e o aviso sumiu de novo, sem
ninguem editar nada.

So que desta vez parou para o outro lado, e o texto fixo mentiria: a balanca SUBIU
0,3 kg, o musculo subiu 0,2 kg e o percentual de gordura CAIU. O aviso que existia
dizia o contrario disso ("o peso que saiu era musculo", "o percentual subiu"). Agora
`GORDURA_PARADA.musculoCaiu` separa os dois casos, e cada um tem o seu texto, a sua
cor e o seu titulo.

## Numeros derivados, nao digitados

Cada numero visivel na pagina vem de `sessoes.js` por `derivar.js`: os tiles da
abertura, as contagens de medicoes, a faixa da massa magra, o IMC atual, o tronco
no mapa do corpo, a pontuacao e a idade corporal. Acrescentar uma medicao e
editar UM arquivo (`src/data/sessoes.js`); o resto da pagina se reescreve.

## A meta de 60 kg foi batida em 21/12

Em 151 dias o peso saiu de 71,0 para 59,6 kg: 0,4 kg ABAIXO dos 60. E a massa magra
fechou o periodo exatamente onde comecou, 39,5 kg, entao `fracaoGordura` deu 100%:
cada quilo que saiu da balanca era gordura.

Isso quebrou a secao da rota, que presumia uma meta ainda por alcancar. `restante`
virou NEGATIVO (−0,4), a barra empilhada recebeu um segmento de tamanho negativo e o
texto dizia **"104% do caminho"** e **"Faltam −0,4 kg"**. Agora `atingiu` separa os
dois casos: a barra fica inteira verde e arredondada dos dois lados, o cabecalho do
cartao troca para "Meta alcancada" e a frase diz em quantos dias e quanto abaixo.

O titulo da secao 2 voltou sozinho para **"A faixa laranja encolhe. A verde nao."**
Ele so troca para a versao com dois numeros quando `RESUMO.dMagra < 0`, e com a
massa magra de volta aos 39,5 o delta e exatamente zero.

## Quando o laudo vem cortado

A digitalizacao de 21/12 cortou a margem direita e tres campos ficaram ilegiveis:
**grau de gordura visceral** (nenhum digito), **idade corporal** (so um "6") e
**RCQ** (so "0.8"). Os tres SOMEM do registro, como ja acontecia com `whr` em 25/09
e 01/10 e com `idadeCelular` em 29/10.

Em 28/12 o laudo veio inteiro e os tres voltaram (visceral 8, idade corporal 65,
RCQ 0,84), entao a frase sobre o laudo cortado e os sufixos "últ. 10/dez" sairam da
tela sozinhos. O mecanismo so aparece enquanto o buraco existe.

O perigo aqui nao era o campo vazio, era o que o codigo fazia com ele.
`faixaVisceral(undefined)` caia no ultimo ramo e devolvia **'vermelha'**: a legenda
ia AFIRMAR que a gordura visceral tinha ido da faixa amarela para a vermelha, que e
o oposto do que os dados mostram (o ultimo valor legivel e 9, verde). `RESUMO`
tambem produzia dois `NaN`.

Agora os tres consumidores passam por `ultimoCom(campo)`, que ja existia para o
`whr`: a tela mostra o ultimo valor que EXISTE, diz de quando ele e, e a legenda
avisa que o laudo mais recente veio cortado nesse campo. Os deltas do `RESUMO` dao
`null` em vez de `NaN`.

## A meta de 60 kg

`META_PESO` em `src/lib/derivar.js`. Veio de fora dos laudos, e por isso esta
declarada la em cima como constante e nao inferida de campo nenhum.

Os laudos trazem um `pesoAlvo` proprio (50,3 kg no laudo mais recente), que e a
sugestao do aparelho a partir de altura e idade. Esse campo continua nos dados, mas
nao manda em nada: a barra de progresso e a linha pontilhada dos graficos usam os
60 kg. Nessa meta o IMC fica em 26,0, logo acima da faixa saudavel, e o caminho de
71,0 kg foi andado por inteiro em 21/12, e 0,4 kg alem.

## A segunda balanca

Em 25/09 entrou um segundo aparelho, que mede a mesma pessoa no mesmo dia com
poucos minutos de diferenca. Ele vive em `SESSOES_LUMI`, separado, e **nunca entra
nas series da primeira**: somar as duas inventaria variacao que e so diferenca de
aparelho. `PARES` e `CONFRONTO` em `derivar.js` so as cruzam nos dias em que as
duas mediram.

As duas quase nao discutem o peso (0,2 kg de distancia), mas discordam em 2,5 kg
sobre quanto daquele peso e gordura, e nos primeiros seis dias apontaram direcoes
opostas: a primeira viu a gordura subir 0,3 kg, a segunda viu cair 0,3 kg. Com dois
pontos nenhuma provou nada, e a secao diz isso.

A segunda nao mede desde 29/10. `SO_BALANCA_1` em `derivar.js` lista os dias em que
so a primeira mediu depois que a segunda ja existia; a legenda citava essas datas
uma a uma ate virarem cinco, e agora conta QUANTAS medicoes a serie principal andou
sem ela.

Com o terceiro par, a discordancia de DIRECAO deixou de valer: no intervalo inteiro
as duas veem gordura caindo. O titulo da secao e o aviso saem de
`CONFRONTO.direcaoOposta`, entao os dois trocaram sozinhos. A diferenca de NIVEL
continua sendo o assunto da secao.

Em 29/10 a diferenca de nivel tambem sumiu: as duas mediram **23,0 kg** de gordura
no mesmo dia, depois de terem chegado a 2,5 kg de distancia. O cartao do dia tem um
texto proprio para quando a diferenca e exatamente zero, porque "0,0 kg de diferenca"
e uma frase que ninguem escreveria.

A segunda balanca traz tres medidas que a primeira nao da: angulo de fase, idade
celular e a divisao da agua entre dentro e fora das celulas.

Na mesma data a primeira balanca recebeu uma atualizacao de software e parou de
imprimir a relacao cintura/quadril, que voltou em 08/10. O campo `whr` simplesmente
some das sessoes em que o aparelho nao o imprimiu, em vez de ser preenchido com um
numero inventado; `ultimoCom('whr')` devolve a medicao mais recente que ainda tem o
campo, e a tela diz de quando ela e quando nao e a ultima.

## Quando a ultima medicao contradiz a serie

Em 20/11 a balanca caiu 1,1 kg e a gordura SUBIU 0,9 kg: os 2,0 kg que sairam eram
massa magra, a maior perda de massa magra de toda a serie, e o percentual de gordura
subiu 2,1 p.p. A abertura teria dito "10,9 kg a menos, e 80,7% vieram da gordura" e
nada na tela contaria que a ultima semana foi inteira no sentido oposto.

`REVERSAO` em `derivar.js` olha so o ULTIMO intervalo e dispara em duas condicoes,
nenhuma com numero magico e as duas se apagando sozinhas na medicao seguinte:

- a balanca desceu e a gordura SUBIU (o peso que saiu nao era gordura), ou
- e a maior perda de massa magra de toda a serie.

O aviso sai no mesmo lugar do aviso da gordura parada, e os dois podem aparecer
juntos se um dia as duas condicoes valerem ao mesmo tempo.

Em 10/12 ele se apagou sozinho, que era o teste de verdade: a gordura caiu 0,1 kg e
a massa magra subiu 0,2, entao nenhuma das duas condicoes vale mais e o bloco
vermelho sumiu sem ninguem editar nada.

A mesma medicao derrubou o titulo da secao 2, que afirmava **"A faixa laranja
encolhe. A verde nao."** A verde encolheu: 39,4 para 37,4 kg num intervalo so, e o
minimo da serie. O titulo passou a sair dos dois numeros (`A faixa laranja encolheu
8,8 kg. A verde, 2,1.`) e volta a frase antiga sozinho se a massa magra voltar a
fechar o periodo no positivo. A legenda tambem parou de dizer que a massa magra
"fica na mesma faixa o tempo todo", porque ja nao fica.

## O ponto fora do padrao do tronco

O rodape do mapa de calor explica o quadrado verde-agua do tronco em 13/08 como
provavel falha de contato de pele. `TRONCO_FORA_DO_PADRAO` em `derivar.js` achava
esse ponto pegando a MENOR leitura do historico, e isso quebrou em 29/10.

O tronco vinha caindo de verdade no fim da serie (16,0 · 16,0 · 15,9 · 14,4 · 10,6),
entao o minimo global passou a ser a medicao mais recente, e o rodape ia chamar de
falha de contato o fim de uma queda real. Um ponto fora do padrao e o que destoa de
QUEM ESTA AO LADO dele, nao o menor de todos: a derivacao compara cada leitura com
a media dos seus vizinhos imediatos e devolve a de maior desvio, com os dois
vizinhos junto. 13/08 continua ganhando (12,2 entre 17,3 e 16,7, desvio 4,8), e o
texto cita os vizinhos em vez da faixa global, que e a evidencia real da frase.

**E preciso DOIS vizinhos, nao "pelo menos um".** Essa parte faltou na primeira
versao e quebrou a pagina em 13/11. Uma PONTA da serie so tem um lado; comparada
contra ele sozinha, ganha um desvio enorme sempre que esse unico vizinho for o
anomalo. Em 13/11 o tronco voltou a 15,9 logo depois do 10,6 de 29/10, a ponta
virou "o ponto fora do padrao" por estar do lado dele, e o rodape — que diz
"espremido entre um dia e outro" — leu um segundo vizinho que nao existia e
derrubou a tela. O texto ja presumia dois vizinhos; o codigo e que permitia um.

A queda do tronco que parecia uma tendencia nao era: `TRONCO_QUEDA_FINAL` exigia
tres quedas seguidas, 13/11 subiu de volta a 15,9, a corrida se quebrou e a frase
sumiu sozinha. Foi o motivo de ela nunca ter dito a causa.

## Quando o laudo nao traz um campo

Acontece duas vezes nesta serie, por motivos diferentes, e o tratamento e o mesmo:
o campo SOME do registro em vez de ser preenchido com um numero inventado.

- `whr` nos laudos de 25/09 e 01/10, que a atualizacao de software deixou de imprimir.
- `idadeCelular` no laudo da segunda balanca de 29/10, que imprimiu **N/D**.

`ultimoCom(campo, lista)` devolve a medicao mais recente que ainda tem o campo, e a
tela diz de quando ela e quando nao e a ultima. `CONFRONTO.dIdadeCelular` virou `null`
em vez de `NaN` quando uma das pontas nao tem o valor.

## O perfil do aparelho

Dois laudos (08/10 e 13/11) sairam num perfil de visitante da balanca em vez do
perfil dela. Isso so importaria se o perfil carregasse altura ou idade erradas,
como em 31/07: os dois cabecalhos trazem 152 cm e 64 anos, entao a composicao vale.

## A medicao de 31/07

Foi feita com **165 cm** no cadastro em vez de **152 cm**. Bioimpedancia deriva quase
tudo da altura, entao aquele laudo inteiro sai errado: ele registra +8,9 kg de musculo
e −10,9 kg de gordura em oito dias.

A sessao **nao foi descartada**. `composicaoValida: false` separa as duas metades:

- **Continua valendo** o que os sensores mediram direto e nao passa pela altura:
  o peso de 69,8 kg e as cinco impedancias. Aparecem na linha do peso (secao 2) e
  no mapa de sinais (secao 10).
- **Fica de fora** tudo que e derivado: gordura, musculo, agua, IMC, visceral, TMB,
  idade corporal e os segmentos. Esses campos vivem sob a chave `relatado`, preservados
  para a secao 9 mostrar exatamente o tamanho do erro, e nunca entram nas series.

Nenhum valor foi recalculado ou estimado para tapar o buraco. Os intervalos da secao 3
sao computados entre medicoes validas consecutivas, entao 23/07 liga direto em 06/08.

## Rodar

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # dist/
npm run preview
```

## Publicar no GitHub Pages

`vite.config.js` usa `base: './'`, entao o mesmo build serve tanto em
`usuario.github.io/<repo>/` quanto na raiz, sem precisar acertar o nome do repositorio.

`.github/workflows/deploy.yml` ja faz build e deploy a cada push na `main`. Do lado do
GitHub falta so uma coisa: **Settings → Pages → Source: GitHub Actions**.

## Estrutura

```
src/
  data/sessoes.js     transcricao literal dos laudos das duas balancas, nada calculado aqui
  lib/derivar.js      intervalos, deltas, resumo, faixas de IMC
  lib/tema.js         cores e a base de tooltip (confine: true em todas)
  lib/echarts.js      import enxuto do ECharts
  components/         Grafico (wrapper com ResizeObserver) e Secao
  sections/           uma tela por arquivo
```

## Notas de leitura

Bioimpedancia **estima** a composicao, nao a mede. Hidratacao, horario e alimentacao
mexem no resultado, entao o que vale e a tendencia ao longo das semanas, nao a casa
decimal de um dia isolado. Massa magra aqui e sempre `peso − gordura`, para que as
duas faixas empilhadas fechem o peso exato sem sobra de arredondamento.
