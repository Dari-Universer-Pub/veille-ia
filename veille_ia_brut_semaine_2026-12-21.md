# Veille IA brute — semaine du 2026-12-21

Période couverte : 14/12/2026 → 21/12/2026 (7 derniers jours avant le run).

## Baisses de prix de modèles / API

Aucune actualité IA significative des 7 derniers jours dans cette catégorie (les baisses de prix identifiées lors des recherches datent de juillet 2026 — hors fenêtre — et aucune annonce fraîche n'a pu être confirmée pour la semaine du 14 au 21/12/2026).

## Nouveaux modèles locaux et open-source

### DeepSeek V4.1 Flash 1214
- **Catégorie** : open-source / agents / MoE
- **Date de publication** : 14/12/2026
- **Résumé** : DeepSeek met à jour son modèle V4.1 Flash (checkpoint « 1214 ») avec de meilleures capacités d'usage d'ordinateur (computer use) et la prise en charge des appels d'outils en parallèle, réduisant les allers-retours lors de tâches agentiques longues. Les poids sont publiés sous licence MIT sur Hugging Face/ModelScope ; le modèle aurait été entraîné conjointement sur GPU Nvidia et puces Huawei Ascend 950DT, avec un contexte annoncé à 1M tokens.
- **Lien source** : https://www.testingcatalog.com/deepseek-releases-v4-1-flash-1214-with-better-computer-use/

### Mistral 5 Flash et Mistral 5 Nano
- **Catégorie** : open-source / MoE / modèles locaux
- **Date de publication** : 17/12/2026
- **Résumé** : Mistral AI publie en preview publique deux modèles MoE à poids ouverts co-développés avec Nvidia : Mistral 5 Flash (≈422B paramètres totaux, ≈24B actifs, orienté agents/code) et Mistral 5 Nano (≈95B paramètres totaux, ≈7B actifs, optimisé pour tourner sur un seul GPU Nvidia Hopper). Les deux modèles disposent d'une fenêtre de contexte de 1M tokens. La licence serait une « Mistral Ecosystem Open Weight License » avec des restrictions d'hébergement à grande échelle pour les entreprises à plus d'1Md$ de revenus (détails à vérifier sur Hugging Face).
- **Lien source** : https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview

### Nvidia Nemotron 3.5 Decision 8B
- **Catégorie** : open-source / modèles locaux / agents
- **Date de publication** : 15/12/2026
- **Résumé** : Nvidia publie en poids ouverts un modèle de « décision » de ~8,5B de paramètres, conçu non pas pour générer du texte libre mais pour choisir parmi une liste d'options (quel outil appeler, quel modèle doit traiter une requête, si une action est sûre). Une version 4-bit tiendrait en 4-6 Go de mémoire contre ~17 Go en version complète, visant un usage agentique local/edge.
- **Lien source** : https://www.unite.ai/nvidia-releases-nemotron-3-5-decision-for-structured-agent-choices/

### Phonon 4.5M / 6.8M / 13M (Gradium)
- **Catégorie** : open-source / miniaturisation
- **Date de publication** : 15/12/2026
- **Résumé** : Gradium publie une famille de très petits modèles de synthèse vocale hors-ligne (de 4,5 à 13 millions de paramètres), à poids ouverts sous licence non-commerciale, destinés à des usages embarqués/offline.
- **Lien source** : https://thursdai.news/releases/2026-12

## Miniaturisation, quantisation (GGUF, GPTQ, AWQ)

Rien de clairement nouveau cette semaine sur ce créneau spécifique (quantisations GGUF identifiées datent du 05/12/2026, hors fenêtre). À noter toutefois la miniaturisation portée par Nemotron 3.5 Decision 8B et les modèles Phonon ci-dessus (poids ouverts, versions 4-bit/edge).

## Hardware IA (NPU, puces, edge AI, Nvidia, Apple, Qualcomm)

Aucune annonce matérielle clairement datée de la semaine du 14-21/12/2026 n'a pu être confirmée (les annonces identifiées — Jalapeño d'OpenAI/Broadcom, AI200/AI250 de Qualcomm — sont antérieures, de juin/octobre 2026).

## Sorties majeures de modèles + benchmarks

### Gemini Live 1 et Gemini Live Duplex 1 (Google DeepMind)
- **Catégorie** : sortie majeure / multimodal
- **Date de publication** : 16/12/2026
- **Résumé** : Google DeepMind lance deux modèles vocaux : Gemini Live 1, un modèle conversationnel tour-par-tour avec interruptions et support de 70+ langues, et Gemini Live Duplex 1, qui gère en continu audio, vidéo et partage d'écran avec capacité de réaction en milieu de phrase.
- **Lien source** : https://thursdai.news/releases/2026-12

### Benchmarks croisés Mistral 5 / DeepSeek V4.1 Flash
- **Catégorie** : benchmarks
- **Date de publication** : 17/12/2026 (rapporté)
- **Résumé** : Sur l'Artificial Analysis Intelligence Index, Mistral 5 Flash obtiendrait un score d'environ 40-40,4, proche de DeepSeek V4.1 Flash 1214 crédité d'environ 41, et Mistral 5 Nano d'environ 35,7-36. Mistral 5 Flash serait ainsi présenté comme le meilleur modèle ouvert hors Chine sur cet indice (à confirmer auprès d'Artificial Analysis).
- **Lien source** : https://cryptobriefing.com/mistral-5-flash-tops-open-models-outside-china/

## Tendances : agents autonomes, multimodaux, reasoning, MoE

### Thinking Machines — Inkling Interaction
- **Catégorie** : tendance / multimodal / agents
- **Date de publication** : 17/12/2026
- **Résumé** : Thinking Machines Lab lance en preview limitée « Inkling Interaction », un modèle qui écoute et parle en continu (voix, caméra, écran) tout en exécutant des tâches d'arrière-plan, capable de « forker » des branches courtes pour appeler des outils puis fusionner les résultats dans la conversation. Playground web gratuit (US, 18+), API en liste d'attente ; pas de poids publiés.
- **Lien source** : https://thinkingmachines.ai/news/inkling-interaction/

### Modèles de décision pour agents (Nemotron 3.5 Decision, écosystème « Jev »)
- **Catégorie** : tendance / agents
- **Date de publication** : 15-16/12/2026
- **Résumé** : Plusieurs acteurs (Nvidia avec Nemotron 3.5 Decision, TypeSafe AI avec Jev 1.16, Salesforce avec Koa Decisions preview) publient cette semaine des modèles spécialisés dans la prise de décision structurée pour des agents (choix d'outils, routage, sécurité d'action), confirmant une tendance vers des petits modèles dédiés à la décision plutôt qu'à la génération de texte libre.
- **Lien source** : https://thursdai.news/releases/2026-12

---
*Note méthodologique : plusieurs sources secondaires consultées (agrégateurs, blogs, LinkedIn) donnaient des informations contradictoires ou non datées ; seules les informations recoupées avec une date de publication identifiable dans la fenêtre du 14-21/12/2026 ont été retenues ci-dessus. Les chiffres de benchmarks « auto-rapportés » par les éditeurs sont signalés comme tels.*
