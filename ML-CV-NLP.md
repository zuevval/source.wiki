# Innopolis | Global AI Challenge 2022

- [Understanding random forest (TowardsDataScience)](https://towardsdatascience.com/understanding-random-forest-58381e0602d2). BTW, I have a saved copy in OneDrive (Documents/innopolis2022)
   - Wisdom of Crowd: the more (low-correlated) classifiers we use in a vote, the higher is the chance of the correct answer (provided that each classifier performs at least slightly better than a random guess)
   - Features should be descriptive (predict something)
   - Bagging (Bootstrap Aggregation): [1 2 3 4 5] -> [1 2 2 6 6] (reduces correlation between trees)
   - Feature Selection: in a standalone tree, for each split, we use a feature that minimizes in-class variation; in the ensemble, we use a random subset of features for each tree.

- A/B tests: Wikipedia
   - Only one feature is changed
   - Student's t-test: two samples from two normal distributions with the same variance (t-distribution: a distribution of deviation of the sample mean from the expectation); Welch's t-test: the same, but variances may be unequal.
   - Fisher's exact test: for contingency tables. Hypergeometric distribution.

- DeepChem
   - Kaggle competition (over long ago)
   - Molecular Fingerprints: **"Training a single model for multiple tasks often works better"** // TODO tell this to Yaroslav?
   - TF(Keras)/PyTorch models: custom models; early stopping via callbacks, TensorBoard, loading pre-trained weights... Computing loses from probabilities...
   - [Introduction to ] graph convolutions: Keras layers `GraphConv`, `GraphPool`, `GraphGather`.
Initially represented as vectors of features (one per node) + bonds, molecules are gradually convolved.

- Drug Discovery in Prevention and Treatment of CoViD-19 ([XuetangX](https://www.xuetangx.com/course/thu1004fu042201intl/4017399))
   - NLP for articles analysis: Causaly (+graphs: drug -> target (gene) -> effect), CoronaWhy, [one more company]
   - https://ghddi-ailab.github.io/Targeting2019-nCoV/ - database mining
 
     <img width=400 src=https://user-images.githubusercontent.com/23435506/152922956-f035669a-96f2-4685-9afc-0771fc213b12.png>
   - Reasoning on known evidence:  (1) Species similarity: drugs inhibiting known SARS/MERS may inhibit SARS-CoViD-19; (2) broad-spectrum antiviral drugs (even some drugs unrelated to viruses may have effects!!!). What if we put higher weights on molecules that are known to have antiviral activity?
   - Early-stage compounds -> different AI models -> selecting models, ensemble predictions -> screening new possibilities (for example, GANs, GCNNs)
# Biographies

- [Пачиков Степан Александрович](https://ru.wikipedia.org/wiki/%D0%9F%D0%B0%D1%87%D0%B8%D0%BA%D0%BE%D0%B2,_%D0%A1%D1%82%D0%B5%D0%BF%D0%B0%D0%BD_%D0%90%D0%BB%D0%B5%D0%BA%D1%81%D0%B0%D0%BD%D0%B4%D1%80%D0%BE%D0%B2%D0%B8%D1%87) (Wikipedia) - Evernote

# NLP

<details>
<summary>List</summary>

- [Text annotation tools for NLP](https://itnext.io/text-annotation-tools-for-nlp-c254f8ee52f7) (Medium member-only, Aug 9, 2021)
> Doccano is a web-based, open-source annotation tool. It supports different teams and is very easy to use.

Well, it's not that easy to install Doccano on Windows

> Prodigy was created by the same team behind SpaCy. <...> It is more than an annotation tool, it is integrated with SpaCy and can be used to train models as well.  <...> Prodigy is powered by active learning which means **it provides semi-automation**.

Good, but $390 for one-time download is a bit too much

> TagTog: web-based text annotation tool, no installation is required

Good, but you cannot create public datasets

</details>

# Unread
<details>
<summary>May help Angelina Braille Reader</summary>

- []()
- []()

</details>

<details>
<summary>Other</summary>

- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
</details>