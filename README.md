# Chatbot RAG évalué, avec détection d'hallucinations

**Cas d'usage : les statuts (2022) et le règlement intérieur de l'ANEM**
(Association des Nigériens, Élèves, Étudiants et Stagiaires au Maroc)

**Abdoul Salam DODO TAHIROU**
En double diplomation : Ingénieur d'État en Intelligence Artificielle et Data Science (EMSI Rabat) et Master 2 MIAGE AI2, Intelligence Artificielle Appliquée (Université Côte d'Azur, Nice). Ancien Secrétaire Général de l'ANEM à Errachidia (2022-2023).

Projet TALN (IA & Science des Données, 5e année, EMSI Rabat), sujet 6.

*English summary: a RAG chatbot over an association's bylaws and internal rules, evaluated on 60 questions with 3 chunking strategies and 2 open LLMs (Qwen2.5-3B/1.5B), with an NLI-based hallucination detector, a tuned refusal threshold, and a manual grading of all answers.*

## Le projet en bref

Un membre pose une question sur les textes de l'association. Le chatbot cherche les passages utiles, répond uniquement avec eux, cite ses sources et refuse de répondre quand l'information n'y figure pas. Un détecteur d'hallucinations vérifie ensuite chaque phrase de la réponse.

| Étape | Choix |
|---|---|
| Découpage des textes | 3 stratégies : fixe, article, blocs |
| Recherche | `intfloat/multilingual-e5-base`, similarité cosinus, k = 3 |
| Génération | `Qwen2.5-3B-Instruct` et `Qwen2.5-1.5B-Instruct`, génération déterministe |
| Détecteur d'hallucinations | `mDeBERTa-v3` XNLI : une phrase est soutenue si P(entailment) ≥ 0,5 |
| Refus de répondre | consigne + seuil de similarité τ (choisi sur dev, vérifié sur test) |
| Évaluation | 60 questions, 6 configurations, baseline sans RAG, ablations, correction humaine |

## Résultats

Meilleure configuration : **Qwen2.5-3B avec découpage en blocs**.

| Configuration | Exactitude | Refus justifiés | Fidélité | Hallucination | Bon article retrouvé |
|---|---|---|---|---|---|
| Qwen2.5-3B, blocs | 61 % | 100 % | 83 % | 20 % | 98 % |
| Qwen2.5-3B, article | 61 % | 100 % | 74 % | 28 % | 98 % |
| Qwen2.5-3B, fixe | 59 % | 100 % | 67 % | 30 % | 93 % |
| Qwen2.5-1.5B, blocs | 50 % | 86 % | 71 % | 28 % | 98 % |
| Qwen2.5-1.5B, article | 50 % | 86 % | 62 % | 33 % | 98 % |
| Qwen2.5-1.5B, fixe | 37 % | 79 % | 66 % | 40 % | 93 % |
| Sans RAG (baseline, 3B) | 0 % | 100 % | 62 % | 8 % | n/a |

Points à retenir :
- Le chatbot refuse correctement les 14 questions sans réponse (14 sur 14).
- Sans RAG, le même modèle ne répond correctement à aucune question.
- **Correction humaine des 60 réponses** : sur les 46 questions qui ont une réponse, 16 sont exactes (35 %) et 40 au moins partielles (87 %), contre 61 % selon les mots-clés automatiques, qui sont donc trop généreux.
- Le détecteur d'hallucinations signale 12 réponses, dont 3 sont confirmées à la main : c'est une alerte à relire, pas un verdict (précision 25 %, rappel 60 %).
- Point faible : quand les statuts et le règlement se contredisent, aucune des 8 réponses concernées ne signale le désaccord.
- Le seuil de refus n'apporte rien ici : la consigne fait déjà refuser les questions sans réponse.

![Recherche](resultats/fig_retrieval.png)
![Configurations](resultats/fig_configurations.png)
![Seuil](resultats/fig_seuil.png)

## Contenu du dépôt

```
Notebook_RAG_ANEM.ipynb      notebook complet, commenté section par section
article/Article_TALN_ANEM.pdf  article du projet
data/questions_anem.csv      les 60 questions, réponses attendues, passages et mots-clés
resultats/                   tableaux, figures, réponses par configuration, grille de correction humaine
requirements.txt
```

## Lancer le notebook

1. Ouvrir `Notebook_RAG_ANEM.ipynb` dans Google Colab et choisir un GPU (T4).
2. Fournir les trois fichiers demandés à la section 2 : les statuts (PDF), le règlement intérieur (PDF) et `data/questions_anem.csv`.
3. Exécuter les cellules dans l'ordre. Durée totale : environ 40 à 60 minutes. Chaque configuration est sauvegardée dans `resultats/`, ce qui permet de reprendre après une coupure.

Pour un test rapide, mettre `TEST_RAPIDE = True` dans la cellule de paramètres (8 questions).

## Limites

- Corpus petit, deux textes courts : les écarts entre découpages sont à interpréter avec prudence.
- Les 60 questions ont été écrites par l'auteur, qui connaît bien les textes : un biais est possible.
- Les mots-clés et le détecteur NLI sont des mesures approchées, d'où la correction humaine.
- Modèles modestes (1,5 et 3 milliards de paramètres).
- Le chatbot n'est pas un conseil juridique et ne remplace pas les organes de l'ANEM en cas de litige.

## Données

Les PDF officiels de l'ANEM ne sont pas inclus dans ce dépôt. Ils ne contiennent aucune donnée personnelle, mais ce sont des documents de l'association.
