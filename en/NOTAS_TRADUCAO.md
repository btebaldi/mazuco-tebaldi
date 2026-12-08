# Notas da tradução — versão em inglês (BRE)

A tradução mantém seções, subseções, parágrafos, equações, tabelas e rótulos (`tab:...`) do original. Os pontos a revisar estão marcados no código com `% REVIEW` (não aparecem no PDF).

## A. Alterações já aplicadas (mínimas)

1. **Título**: usei o título em inglês já escolhido ("When Does Central Bank Communication Help Forecast Inflation? Evidence from Brazil's Copom Minutes"). A tradução literal do título em português ficou em comentário no `main.tex`.
2. **Citações**: `abntex2cite` (ABNT) → `natbib` + `apalike` (autor-ano). `\citeonline` → `\citet`; `\cite` → `\citep`. No `.bib`, meses, cidades e notas foram traduzidos; títulos de obras em português foram mantidos.
3. **Referências cruzadas**: os números fixos ("Seção 4.1.5", "Tabela 7") viraram `\label`/`\ref`. A "Seção 4.2.2.1" citada no texto não existia (era um `\paragraph` sem número); ela passou a ser a subsubseção **4.2.3 Model evaluation**.
4. **"a autora deste trabalho"** → "to the best of our knowledge" (o artigo tem dois autores).
5. **Resumo**: acrescentei "Brazil's official consumer price index" após IPCA e "in mean squared forecast error" após 10.2%.
6. Vírgula decimal → ponto; "Newey e West (1987)" escrito à mão → `\citet{newey1987}`.

## B. Inconsistências encontradas (não corrigidas, marcadas com `% REVIEW`)

1. **Seção 5.4, último parágrafo**: diz que o R² ajustado sobe "13,3 pontos" em 12 meses, mas a Seção 5.2 e a Tabela 4 dão 0,134 (0,378 − 0,244). O correto é 13,4.
2. **Seção 5.4, último parágrafo**: diz que "o ARX supera, com significância estatística, todas as especificações alternativas". Mas, contra o ETSX, a Tabela 6 (Painel B) só mostra significância em h = 3 (p = 0,191 e 0,306 em h = 6 e 12).
3. **ETS vs ETSX**: o texto afirma que a diferença é "significativa a 1% nos três horizontes", mas esse teste não aparece em nenhuma tabela. A conclusão sobre "modelos de memória curta" depende dele, então vale reportá-lo (uma linha ou um painel na Tabela 6).
4. **Conclusão, último parágrafo**: diz que há ganho preditivo "em modelos de memória curta, mas não em modelos que já incorporam a persistência". Isso conflita com o ganho de 10,2% do ARX em 12 meses. Sugestão: "... e, nos modelos que já incorporam a persistência, apenas em 12 meses".
5. **Os 10,2%** se referem ao MSFE (razão 0,898). Em RMSE, a redução é de cerca de 5,2% (1,895 → 1,796). Convém explicitar isso também na conclusão.
6. **Notação do ETS**: a equação usa π_t para a série mensal, que no resto do texto se chama r_t.
7. **MQO em vez do BVAR**: a justificativa ("mantendo a consistência de estimação") é fraca para um parecerista. Sugiro argumentar pela regressão direta h passos à frente, equação única, que é estimada naturalmente por MQO.

## C. Melhorias textuais propostas (não aplicadas)

1. **Introdução**: remover a frase "Section 1 offers a brief introduction". Ela é redundante.
2. **Introdução**: o 4º parágrafo (Woodford, Gürkaynak et al., Blinder et al., Bulíř et al., Barbaglia et al.) repete quase literalmente a revisão de literatura. Pode ser reduzido a 2–3 frases.
3. **Introdução**: acrescentar um parágrafo com os principais resultados e as contribuições, em números: rejeição do teste CW nos três horizontes com 10 PCs, ganho de 10,2% em 12 meses e PC1 sem conteúdo preditivo. Em periódicos de língua inglesa, isso costuma estar na introdução.
4. **Revisão de literatura**: é longa e contém material didático (CBOW/Skip-gram, definição de PCA, decomposição espectral). Sugiro mover a parte de método para a Seção 4 ou encurtá-la.
5. **Seção 4.1.1**: repete a Seção 3.2. Basta uma frase remetendo a ela.
6. **"the exercise that this paper replicates"** (Seção 4.1.2): como há diferenças (frequência mensal, MQO, embeddings não recursivos), "adapts" é mais preciso que "replicates".
7. **Embeddings estimados uma única vez na amostra completa**: um parecerista provavelmente vai pedir um teste de robustez com os embeddings reestimados recursivamente, como em Araujo et al. Vale antecipar isso.
8. **Submissão à BRE**: incluir uma declaração de disponibilidade de dados e código (as atas e a série SGS são públicas) e conferir se o texto está anonimizado.
