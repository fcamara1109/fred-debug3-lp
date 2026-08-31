---
title: "Passo 6 no fred_debug3: o que muda quando o cliente já tem página que converte"
type: analise
created: 2026-08-31
tenant: fred_debug3
---

# O modo é enxerto, não reescrita

**Referência:** `https://drfrederico.clinicagastrus.com/`, baixada da URL viva em 31/08/2026 e
conferida por três frases âncora ("Sei que não é fácil falar disso", "O que você já deixou de
fazer", "ligadura elástica"). Ela bate byte a byte com `fred/wiki/concepts/marca-dr-frederico/dist/index.html`.
**Nova:** `site/index.html`, que é a referência mais nove enxertos.

Duas rodadas anteriores (`fred_debug` e `fred_debug2`) reescreveram esta página inteira e as
duas perderam, por dobra e por voz. O laudo está em
`fred/wiki/concepts/marca-dr-frederico/feedback-tentativas-lp-2026-08-30.md`.

**A regra que essa rodada obedece: página que já converte com dinheiro real é hipótese
vencedora. O ônus da prova é de quem troca.** Então esta rodada não propõe página nova. Ela
propõe nove trocas de linha, cada uma isolada, cada uma fora da primeira dobra, e mede o que
cada uma custou.

---

## O gabarito, escrito antes e agnóstico de autor

Quatro medidas de render, todas de `_shared/tools/gabarito_dobra.py`. Nenhuma delas depende de
convenção minha, e nenhuma delas dá nota. Foi escrito antes de eu tocar no HTML.

| medida | no ar (A) | A + 9 enxertos |
|---|---|---|
| dobra 844: categorias de decisão cobertas (0 a 6) | 6 | **6** |
| dobra 640: categorias cobertas | 5 | **5** |
| rolagem até a primeira prova de terceiro (390x844) | 301px | **301px** |
| desktop: grupos de informação paralela | 5 | **5** |
| desktop: itens paralelos | 25 | **25** |
| desktop: altura por palavra publicada | 6,1 | **5,9** |
| altura no celular (390) | 7242px | 7413px |
| palavras publicadas | 806 | 840 |

**Leia assim:** a dobra não perdeu nada, a grade não virou pilha, e a página ficou mais densa
(5,9 contra 6,1), porque as 34 palavras que entraram custaram 54px de altura no desktop. Era
exatamente isso que as duas reescritas não conseguiram: elas melhoraram a camada mensurável e
estragaram a dobra. Aqui a dobra está intacta porque **ninguém encostou nela**.

---

## Onde a página no ar ganha, e isto vem ANTES do veredito

Regra nova de método: a evidência contrária se pesa antes de decidir, senão ela é decoração.
Em 19 blocos avaliados nas duas rodadas anteriores, nenhuma concessão mudou um placar.

1. **A dobra dela é melhor que qualquer coisa que eu escrevi em duas tentativas.** "Sei que não
   é fácil falar disso. Pode falar comigo." resolve, em nove palavras e em primeira pessoa, o
   que as duas reescritas tentaram resolver com uma tese sobre 20 anos de carreira. Não encostei
   nela e não pretendo encostar sem teste A/B.
2. **A faixa dela estava certa e eu tinha estragado.** Na rodada anterior virou "46 convênios" e
   "segunda a sexta". Contagem de convênio manda procurar carteirinha em vez de marcar, e
   horário comercial não é diferencial. Voltou pro original, corrigido só na ambiguidade.
3. **O enxerto que eu ia propor já estava feito.** O laudo recomendou que os elementos animados
   nascessem visíveis, pra a página não ficar metade invisível se o JS não rodar. **Medi: com JS
   desligado, 1 elemento fica invisível, não 34.** A classe `.reveal` é adicionada pelo próprio
   script, então sem script não existe nada escondido. A recomendação já estava atendida e eu
   teria "consertado" o que funciona.
4. **O custo do piso de fonte era menos da metade do estimado.** O laudo estimou cerca de 600px
   de altura no celular. Medido: **222px** (7413 para 7635, 3%). Erro de estimativa a favor do
   enxerto, e ele muda a decisão que estava em espera.

**Uma dessas quatro virou o resultado:** a número 3 matou um enxerto que eu ia aplicar. Se eu
tivesse seguido o laudo sem medir, teria mexido no script de animação de uma página que já
degrada certo, com risco e sem ganho.

---

## Os nove enxertos, um a um

Nenhum toca na primeira dobra. Cada um substitui uma linha por outra.

| # | Bloco | Estava | Ficou | Por quê |
|---|---|---|---|---|
| 1 | Fecho | "Saber mais" | "Falar pelo WhatsApp" | É o pior microcopy da página. "Saber mais" não diz o que acontece ao clicar, e o clique vai pro WhatsApp de qualquer jeito. Custo zero, e é o enxerto mais barato da lista |
| 2 | Faixa | "Agendamentos 24h" + "Atendimentos todos os dias" | "Agendamento todos os dias, a qualquer hora" | As duas linhas diziam a mesma coisa, e a segunda era lida como "o médico atende domingo", o que os três endereços desmentem duas seções abaixo. Uma linha inequívoca no lugar de duas ambíguas |
| 3 | Por que ele | "Experiência pra decidir o melhor caminho do seu caso." | "Vinte anos nessa conversa mudam o jeito que a sua consulta começa." | A primeira qualquer concorrente da praça cola no site dele sem mentir. A segunda diz o que a experiência **faz com a sua consulta**, que é a única forma de experiência que o leitor sente |
| 4 | Prova | "Quem já passou por aqui, recomenda." | "Quem já sofreu com isso escreveu o que aconteceu." | Clichê de categoria virou promessa do que vem abaixo. E é verdade: os relatos abaixo descrevem o que aconteceu |
| 5 | Locais | "Consulte a disponibilidade pelo WhatsApp" | "Confirme o horário pelo WhatsApp antes de sair de casa." | "Disponibilidade" é palavra de folheto. O custo real que a linha evita é a viagem perdida, e ela passa a dizer isso |
| 6 | FAQ "Dói?" | "pelas técnicas menos invasivas possíveis" | "Para muita gente o exame incomoda mais pela vergonha do que pela dor." + o que acontece na sala | Superlativo sem número virou o medo com nome. **Não é a pergunta "Vou ter que mostrar?", que foi recusada por invasiva e continua fora:** aqui a página responde uma pergunta que o leitor já fez, em vez de perguntar na cara dele |
| 7 | O que você sente | (não existia) | "Pomada de hemorroida não é pomada de fissura." | A melhor linha nova das duas reescritas. Curta, física, e carrega o argumento inteiro do bloco: quem se automedicou com o produto errado não melhorou por causa disso |
| 8 | Rodapé | (não existia) | aviso de conteúdo informativo | Falta na página e é exigível |
| 9 | Fecho | "o trabalho, a intimidade, a viagem, a saída" | entra "a cadeira em que você não senta direito" | A imagem mais específica de qualquer um dos três fechos. Entra sem tirar nenhuma das outras |

**O que ficou de fora, e por decisão do Felipe, não por esquecimento:** a barra fixa
condicional (overengineering), os alvos de toque de 44px em "Ver no mapa" e "Lattes" (links
secundários mesmo), e a pergunta "Vou ter que mostrar?" na FAQ (invasiva). **O que já estava
no ar:** o teal escuro dos textos pequenos e os logos de prova leves.

---

## A variante do piso de fonte, e ela existe pra virar decisão

`site/index-piso15.html`. O enxerto 1 do laudo ficou **em espera**, com o Felipe querendo
conferir com a irmã, que tem problema de vista, se o corpo atual atrapalha de fato. Essa
variante existe pra ele decidir com o número, não com palpite.

| | A + enxertos | A + enxertos + piso 15 |
|---|---|---|
| caracteres abaixo de 15px no celular | 4476 | **991** |
| altura no celular (390) | 7413px | 7635px (**+222px, 3%**) |
| altura no desktop | 4968px | 5070px (+102px) |
| o H1 inteiro cabe na dobra de 360x640 | sim | **sim** |

Os 991 que sobram são rótulo, registro e eyebrow: texto que se lê uma vez, não texto que se lê
corrido. As duas frentes que somem: o corpo dos cards (13,5px) e os depoimentos (14,5px), que
juntos eram 66% do texto miúdo.

**O que isso custa em conversão: não sei, e ninguém sabe.** Página mais alta é mais rolagem. A
única resposta honesta é medir, e a mudança é de CSS, então cabe num A/B barato.

---

## Pendências de terceiro, por nome

1. **Os turnos de cada endereço.** O bloco de locais diz o dia, não o turno ("Segundas, terças e
   quintas"). Turno evita a viagem perdida e eu não posso supor qual é.
2. **Autorização escrita da Edna Rodrigues** pro relato em destaque. A avaliação é pública, mas
   o destaque com nome merece o registro guardado (CFM 2.336/2023).
3. **A FAQ nova de "Dói?" afirma que o exame é feito com o paciente coberto no que não está
   sendo olhado, e que dá pra deixar o exame pro retorno.** Isso desarma a objeção número um do
   nicho e **não pode ser suposto**. Se o consultório não confirmar, as duas frases saem.
4. **Dado de conversão por bloco.** Sem rolagem e clique por CTA, qualquer troca na dobra é
   decreto de design. Com ele, vira teste.

---

## O gabarito da casa reprovou a página que converte em 10 checagens. Oito eram minhas.

O SOP manda rodar o `verifica.py` na página de referência antes de confiar nele, e perguntar,
em cada reprovação: **é defeito, ou só é diferente de mim?** Rodei, e o resultado foi 10
reprovações. Depois da calibração sobrou **1**.

| Reprovava | Veredito | O que mudou no gabarito |
|---|---|---|
| em-dash nas linhas 132 e 540 | **minha** | os dois estão em comentário de CSS e de HTML. Ninguém lê comentário. Passou a reprovar só o em-dash no texto visível, e a avisar sobre os de comentário |
| falta `#wa-last-step` | **minha** | é o id do meu componente. O widget dela funciona com outro. O que reprova de verdade é o lead não ser registrado com o `gclid`, e isso é checado à parte |
| nenhum `data-bloco` | **minha** | atributo que a página no ar não usa. Já tinha sido pego uma vez e voltou. Virou convenção, não defeito |
| 27 tamanhos de fonte, "acima de 14 é chute" | **minha, e a pior** | esse teto reprovava a página que converte e **aprovava as duas reescritas que perderam** (5 e 7 tamanhos). Escala curta parece disciplina e é perda de densidade: informação que cabia numa dobra vira seção. O teto saiu |
| H1 com 22 palavras (teto 20) | **minha** | o H1 quebra em dois spans fazendo dois trabalhos, corrigir a crença em navy e convidar em teal. Contar as duas frases juntas reprovava a melhor headline do arquivo. O teto passou a valer por frase |
| `<h1>` no orçamento de palavra | **minha** | mesma causa |
| 62 `px` contra 12 `rem` | **minha, com ressalva** | é ponto real de acessibilidade e não dá pra chamar de defeito sem medir quanta gente mexe nessa preferência. Virou aviso |
| `font-size` abaixo de 15px no CSS | **minha, e redundante** | lia declaração, não tela, então somava rótulo e registro (pequenos de propósito) com corpo de texto. A checagem de render mede a mesma coisa com piso por papel. Duas checagens medindo o mesmo, e a grosseira mentindo: ficou a boa |
| **texto abaixo do piso, medido no render, em 390 e em 360** | **REAL** | 14 trechos, sendo o pior o corpo dos cards a 13,5px. É o enxerto que está em espera |

**Resultado depois da calibração**, e ele é a decisão inteira em duas linhas:

```
index.html         (no ar + 9 enxertos)             REPROVADO: 1  (o piso de fonte)
index-piso15.html  (no ar + 9 enxertos + piso 15)   APROVADO: 15 checagens, nenhum problema
```

**O gabarito ganhou um modo `--referencia`.** Quando o alvo não é página nossa (auditoria do
site de um cliente, comparação contra concorrente), tudo que é convenção da casa vira aviso e
só defeito real reprova. É o que impede a próxima comparação de mentir a favor de quem
escreveu o teste.
