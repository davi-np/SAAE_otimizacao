# Como dividir a apresentação entre os 4 integrantes?

Roteiro de tempo dos 14 slides de [apresentacao.pdf](../docs/apresentacao.pdf) (fonte em [apresentacao.html](../docs/apresentacao.html)) e três propostas de divisão. O limite é de 12 min. O roteiro soma cerca de 11 min, e o minuto que sobra cobre as trocas de apresentador.

## Índice

- [Roteiro por slide](#roteiro-por-slide)
- [Proposta A — blocos contínuos](#proposta-a--blocos-contínuos)
- [Proposta B — revezamento por fio condutor](#proposta-b--revezamento-por-fio-condutor)
- [Proposta C — blocos contínuos com conclusão compartilhada](#proposta-c--blocos-contínuos-com-conclusão-compartilhada)
- [Comparação e recomendação](#comparação-e-recomendação)

---

## Roteiro por slide

| # | Bloco | Slide | Tempo | Mensagem principal |
|---:|---|---|---:|---|
| 1 | — | Capa | 0:15 | Tema e grupo |
| 2 | Introdução | O problema: quando ligar cada bomba? | 1:00 | Tarifa dobrada na ponta × água que vaza 10%/h |
| 3 | Introdução | A instância: 4ª classe, 48 h | 0:45 | 4 reservatórios reais; demanda sintética criada pelo grupo |
| 4 | Modelo do artigo | O modelo original é linear inteiro-misto | 1:00 | x e z já são contínuos; as binárias só cobram o acionamento |
| 5 | Modelo adaptado | A nova função de custo, termo a termo | 1:00 | Termo 1 mantido do artigo, termo 2 novo, termo 3 substitui o acionamento e elimina as binárias |
| 6 | Modelo adaptado | Dois termos tornam o objetivo não-linear | 0:50 | βx² premia espalhar; ρΔx² suaviza as rampas |
| 7 | Modelo adaptado | Os volumes viram uma função afim | 0:40 | I = b + Mu: sobram só desigualdades |
| 8 | Modelo adaptado | O problema é estritamente convexo | 0:30 | Ótimo global único, logo os métodos devem concordar |
| 9 | Métodos | Dois métodos, implementados de formas diferentes | 1:10 | O que cada um faz, por que foi escolhido, o que a convergência garante |
| 10 | Métodos | LA: convergência por iteração | 0:50 | Violação cai 5 ordens em 5 iterações |
| 11 | Resultados | Os dois otimizadores chegam ao mesmo custo | 0:40 | 27.529,21 nos dois; −33% em f |
| 12 | Resultados | O otimizado mantém o mínimo e enche antes da ponta | 0:50 | Leitura do gráfico do R4; z = 0 |
| 13 | Resultados | Numa comparação justa, 33% vira 17,3% | 0:50 | Termos artificiais e fim de horizonte; artigo: 19,05% |
| 14 | Conclusão | O que fica do trabalho | 0:45 | 3 resultados e 3 limitações |
| | | **Total** | **11:05** | |

Por bloco: Introdução 2:00 (com a capa), Modelo do artigo 1:00, Modelo adaptado 3:00, Métodos 2:00, Resultados 2:20, Conclusão 0:45.

---

## Proposta A — blocos contínuos

Cada pessoa apresenta uma sequência de slides e passa a vez uma única vez. São 3 trocas no total.

| Integrante | Slides | Conteúdo | Tempo |
|---|---|---|---:|
| P1 | 1–4 | Capa, problema, instância e modelo do artigo | 3:00 |
| P2 | 5–8 | Modelo adaptado | 3:00 |
| P3 | 9–11 | Métodos e primeiro resultado (mesmo custo) | 2:40 |
| P4 | 12–14 | Operação das bombas, comparação justa e conclusão | 2:25 |

- **Vantagens:** menos trocas e menos risco de atraso. Cada pessoa domina um assunto inteiro.
- **Cuidado:** P3 abre os resultados no slide 11. Assim, P4 não precisa explicar de novo os números do SLSQP e do LA.

---

## Proposta B — revezamento por fio condutor

Cada pessoa cuida de um "fio" que atravessa a apresentação e volta ao palco quando ele reaparece. São 7 trocas no total.

| Integrante | Fio condutor | Slides | Tempo |
|---|---|---|---:|
| P1 | Física e operação | 1, 2, 6, 12 | 2:55 |
| P2 | Modelagem matemática | 4, 5, 7, 8 | 3:10 |
| P3 | Métodos numéricos | 9, 10, 11 | 2:40 |
| P4 | Dados e conclusões | 3, 13, 14 | 2:20 |

Ordem de entrada:

| Slides | 1–2 | 3 | 4–5 | 6 | 7–8 | 9–11 | 12 | 13–14 |
|---|---|---|---|---|---|---|---|---|
| Quem | P1 | P4 | P2 | P1 | P2 | P3 | P1 | P4 |

- **Vantagens:** todos aparecem ao longo da apresentação. Quem fala de física (P1) explica tanto os termos βx² e ρΔx² quanto o gráfico que mostra o efeito deles. Quem apresenta os dados (P4) volta para mostrar o que eles renderam.
- **Cuidado:** cada troca custa uns 5 s. As frases de passagem precisam estar ensaiadas, por exemplo: "E por que esses termos? O P1 explica o sentido físico."

---

## Proposta C — blocos contínuos com conclusão compartilhada

Parecida com a Proposta A, com duas diferenças. A convexidade (slide 8) passa para quem apresenta os métodos, porque é ela que justifica comparar dois métodos. E o slide 14 é dividido entre os quatro: cada um volta para dizer, em poucos segundos, a conclusão do próprio bloco.

| Integrante | Slides | Fala na conclusão (slide 14) | Tempo |
|---|---|---|---:|
| P1 | 1–4 | Fecha a apresentação e chama as perguntas (5 s) | 3:05 |
| P2 | 5–7 | 1º item: o modelo é contínuo, suave e estritamente convexo (10 s) | 2:40 |
| P3 | 8–10 | 2º item: dois métodos independentes chegam ao mesmo ótimo (10 s) | 2:40 |
| P4 | 11–13 | 3º item e limitações: economia de 17% a 33% (20 s) | 2:40 |

Ordem no slide 14: P2 → P3 → P4 → P1, acompanhando os itens do slide. São 7 trocas no total, mas as 4 do final acontecem com o grupo todo já à frente e são rápidas.

- **Vantagens:** é a divisão mais equilibrada (diferença de 25 s) e termina com o grupo todo à frente, o que reforça que todos participaram (o enunciado avalia cada integrante separadamente).
- **Cuidado:** a conclusão fica fragmentada. Vale ensaiar para não passar de 45 s.

---

## Comparação e recomendação

| | A | B | C |
|---|---|---|---|
| Trocas | 3 | 7 | 7 (4 delas na conclusão) |
| Maior diferença de tempo entre integrantes | 35 s | 50 s | 25 s |
| Risco de passar dos 12 min | baixo | médio | baixo |
| Todos aparecem mais de uma vez | não | sim | sim |

**Recomendação:** a Proposta A, se o grupo tiver pouco tempo para ensaiar, ou a C, se quiser a divisão mais equilibrada e mostrar que todos participaram, com os blocos ainda contínuos. A B funciona melhor se o grupo ensaiar ao menos duas vezes juntos.
