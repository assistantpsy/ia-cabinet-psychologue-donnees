---
license: cc-by-4.0
language:
- fr
pretty_name: "IA au cabinet du psychologue : feu tricolore, checklist et glossaire (assistantpsy.fr)"
tags:
- psychologie
- sante-mentale
- intelligence-artificielle
- deontologie
- rgpd
- ai-act
size_categories:
- n<1K
configs:
- config_name: feu_tricolore
  data_files: data/ia-cabinet-psychologue-feu-tricolore.csv
- config_name: checklist_conformite
  data_files: data/ia-cabinet-psychologue-checklist-conformite.csv
- config_name: glossaire
  data_files: data/ia-psychologue-glossaire.csv
---

# IA au cabinet du psychologue : feu tricolore, checklist et glossaire

Jeu de données ouvert publié par [assistantpsy.fr](https://assistantpsy.fr), ressource française pour les psychologues libéraux. Il reprend trois parties du livre blanc gratuit « IA et déontologie du psychologue » (25 pages) : [https://assistantpsy.fr/livres-blancs/ia-deontologie-psychologue](https://assistantpsy.fr/livres-blancs/ia-deontologie-psychologue).

Langue : français. Droit visé : France (code de déontologie des psychologues, Code pénal, RGPD, Code de la santé publique) et Union européenne (AI Act). État des textes : mi-2026.

## Fichiers

| Fichier | Contenu | Colonnes |
|---|---|---|
| `data/ia-cabinet-psychologue-feu-tricolore.csv` | Les usages de l'IA au cabinet, classés en trois zones : rouge (exclu), orange (possible sous conditions strictes), vert (libre) | `zone`, `usage` |
| `data/ia-cabinet-psychologue-checklist-conformite.csv` | La checklist de conformité en 10 points avant d'utiliser une IA au cabinet | `n`, `point` |
| `data/ia-psychologue-glossaire.csv` | 18 termes (AIPD, AI Act, anonymisation, HDS, pseudonymisation, sycophantie algorithmique…) | `terme`, `definition` |

Encodage UTF-8, séparateur virgule.

## La règle qui résume tout

Aucune donnée de patient ne doit jamais entrer dans un système qui s'entraîne sur les données de ses utilisateurs. L'IA sert le cabinet, jamais la relation thérapeutique.

## Limites

Ce n'est pas un avis juridique. Les politiques des éditeurs d'IA et le calendrier de l'AI Act évoluent : vérifier les textes en vigueur avant toute décision. Le jeu ne contient aucune donnée personnelle.

## Licence et citation

Licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr) : réutilisation libre, y compris commerciale, à condition de citer la source.

Citation : assistantpsy.fr, « IA au cabinet du psychologue : feu tricolore, checklist et glossaire », 2026, https://assistantpsy.fr/livres-blancs/ia-deontologie-psychologue
