# Roteiro de fala dos slides

Arquivo: `docs/slides/decomposicao_de_PRs.pdf` (12 slides). Tempo total alvo: 9 min, com 1 min de folga (limite do vídeo: 10:00). Cada membro diz o nome ao começar a sua parte. Divisão: Leticia, slides 1 a 4 (2:30); Luis, slides 5 a 7 (2:30); Hugo, slides 8 a 12 (4:30). Igual em `ROTEIRO_VIDEO.md`.

| Slide | Título | Quem | Tempo |
|---|---|---|---|
| 1 | Capa | Leticia | 0:10 |
| 2 | Por que a mudança emaranhada atrapalha | Leticia | 0:40 |
| 3 | A pergunta do trabalho | Leticia | 0:40 |
| 4 | De onde vêm os dados | Leticia | 1:00 |
| 5 | Como medimos: o falso positivo | Luis | 0:50 |
| 6 | O teste e a regra de decisão | Luis | 0:40 |
| 7 | Quem relatou falso positivo | Luis | 1:00 |
| 8 | A decisão estatística | Hugo | 1:15 |
| 9 | O que muda na prática | Hugo | 0:45 |
| 10 | Os limites do resultado | Hugo | 1:30 |
| 11 | A resposta e os próximos passos | Hugo | 0:45 |
| 12 | Agradecimento | Hugo | 0:15 |

## Slide 1 — Capa (Leticia, 0:10)

"Somos a Leticia, o Luis e o Hugo. Nosso trabalho reanalisa um experimento publicado sobre decompor pull requests e o efeito disso nos falsos positivos da revisão de código."

## Slide 2 — Por que a mudança emaranhada atrapalha (Leticia, 0:40)

- Na revisão, outra pessoa lê a mudança numa pull request (PR) antes de ela entrar no código.
- Se a PR mistura refatoração e nova funcionalidade, o revisor tem de separar as duas coisas de cabeça.
- Duas formas de entregar a mesma mudança: A, emaranhada, em 1 PR; B, decomposta, em 2 PRs (uma só de refatoração, outra só da funcionalidade).
- O código final é o mesmo. Muda só a forma de entregar ao revisor.

## Slide 3 — A pergunta do trabalho (Leticia, 0:40)

- Pergunta: decompor a mudança em duas PRs altera o número de falsos positivos por revisor?
- Falso positivo: comentário que aponta um problema que não existe no código.
- H0: a média de falsos positivos é igual nos dois grupos (μA = μB). H1: as médias são diferentes (μA ≠ μB), bilateral, com α = 0,05.
- 14 revisores em cada grupo.

## Slide 4 — De onde vêm os dados (Leticia, 1:00)

- Experimento de di Biase et al. (2019), PeerJ Computer Science, acesso aberto (CC BY 4.0).
- 28 revisores, 14 por grupo, sorteio estratificado por experiência. Mesma mudança no JPacman (Java): cerca de 100 linhas em 7 arquivos, com 3 defeitos injetados.
- Não coletamos nada. O pacote dos autores não traz dados por revisor, então reconstruímos os valores individuais a partir da Tabela 2 do artigo.
- Para falsos positivos a solução é única, e o script confere isso.

## Slide 5 — Como medimos: o falso positivo (Luis, 0:50)

- O primeiro autor do artigo original classificou cada comentário como defeito, falso positivo ou sugestão, usando os 3 defeitos injetados como referência.
- Uma contagem por revisor. Em A: 6 revisores com 1 falso positivo e 8 com 0. Em B: 1 com 1 e 13 com 0.
- Por que não só a média: com valores 0 e 1, a mediana é 0 nos dois grupos. A diferença está na proporção de revisores com algum falso positivo.

## Slide 6 — O teste e a regra de decisão (Luis, 0:40)

- Mann-Whitney: é o teste do artigo original e não supõe distribuição normal.
- Fisher exato: com a variável só 0 ou 1 e muitos empates, o protocolo manda usar o teste exato para decidir. Essa regra foi registrada antes da análise.
- O t de Welch não serve: com n = 14 e valores 0 e 1, a média não é aproximadamente normal.
- Efeito medido pelo δ de Cliff, com IC 95%.

## Slide 7 — Quem relatou falso positivo (Luis, 1:00)

- Em A, 43% dos revisores (6 de 14) relataram falso positivo; IC 95% de Wilson de 21% a 67%.
- Em B, 7% (1 de 14); IC de 1% a 31%.
- Média de falsos positivos por revisor: 0,43 em A e 0,07 em B. A mediana é 0 nos dois.
- Apontar para a Figura 1: o eixo começa em zero e as barras de erro mostram a incerteza.

## Slide 8 — A decisão estatística (Hugo, 1:15)

- Teste exato: p = 0,077. Com α = 0,05, H0 não é rejeitada.
- Mann-Whitney assintótico: p = 0,035, que reproduz o p = 0,03 do artigo original. A conclusão muda conforme o teste, por isso relatamos os dois e decidimos pelo exato, que é o adequado a uma VD binária.
- Tamanho de efeito: δ de Cliff = 0,36 (médio), IC 95% [0,03; 0,61].
- Poder de cerca de 0,48: é plausível deixar passar um efeito real (erro do tipo II).

## Slide 9 — O que muda na prática (Hugo, 0:45)

- Pela estimativa pontual, a cada 100 revisões, cerca de 36 seriam poupadas de um comentário infundado.
- O IC vai de 3 a 61 em cada 100: de efeito quase nulo a efeito grande. Ou seja, muita incerteza.
- Defeitos reais encontrados não diferem entre os grupos (p entre 0,27 e 0,74 nas 6 reconstruções possíveis). No artigo original (Tabela 3), o tempo de revisão também não diferiu (p = 0,66). Esse dado não está no nosso artigo; é só contexto, fora da hipótese.

## Slide 10 — Os limites do resultado (Hugo, 1:30)

- Conclusão estatística: 14 por grupo e poder de cerca de 0,48.
- Interna: só há dados agregados, e a reconstrução depende da Tabela 2.
- Construção: falsos positivos classificados por um único pesquisador, sem medida de concordância.
- Externa: um só sistema (JPacman), mudança de 100 linhas e amostra por conveniência.
- Exploratório (fora do protocolo, com ajuste de Holm): os revisores percebem a decomposição (Q8 e Q12), sem ganho de entendimento (Q1 a Q4).

## Slide 11 — A resposta e os próximos passos (Hugo, 0:45)

- Resposta: há indício favorável à decomposição, mas não evidência conclusiva (p = 0,077).
- O que não podemos dizer: que a decomposição reduz falsos positivos de forma comprovada, nem que vale para mudanças maiores ou outros sistemas.
- Próximos passos: (1) obter os dados por revisor; (2) replicar com cerca de 26 por grupo (poder 0,80); (3) testar decomposição × experiência (fatorial 2×2).
- Citar o artigo-base e o repositório: github.com/LuisSilvah/MCEQ_TRABALHO_FINAL.

## Slide 12 — Agradecimento (Hugo, 0:15)

"Obrigado pela atenção." Se o vídeo estiver sendo gravado, encerrar aqui.

## Perguntas prováveis na arguição (todos devem saber responder)

- Por que o teste exato, se o artigo original usou Mann-Whitney? Porque a VD só tem 0 e 1, com muitos empates, e a aproximação normal deixa de ser confiável. O protocolo já previa isso.
- Por que p = 0,035 e p = 0,077 são tão diferentes? Amostra pequena, na fronteira de significância. É por isso que o IC e o poder importam mais que o p isolado.
- Por que os falsos positivos têm solução única, e os defeitos não? Só uma distribuição de contagens com n = 14 reproduz total, mediana, média e DP da Tabela 2 para falsos positivos. Para defeitos há 2 (A) e 3 (B).
- Houve p-hacking ou HARKing? A troca da VD (de defeitos para falsos positivos) e o H1 bilateral estão declarados no protocolo, e o resultado original já era conhecido pela equipe; é uma reprodução crítica.
