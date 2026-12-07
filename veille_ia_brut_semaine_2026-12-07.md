# Veille IA brute — semaine du 2026-12-07

Période couverte : 30/11/2026 → 07/12/2026. Seules les actualités dont la date de publication a pu être clairement identifiée dans cette fenêtre sont retenues. Les informations dont les chiffres/benchmarks ne sont que des déclarations des éditeurs eux-mêmes (non vérifiées indépendamment) sont signalées comme telles.

## Baisses de prix de modèles / API
Rien de daté et confirmé cette semaine en matière de **baisse**. À noter (hors critère, donc non détaillé en catégorie prix) : les tarifs API de Gemini 4 Argon et Gemini 4 Carbon ont au contraire **doublé** le 01/12/2026 à l'expiration de leur tarif de lancement (passant de 2$/10$ à 4$/20$ par million de tokens entrée/sortie) — mentionné ici à titre informatif car daté avec certitude, mais il s'agit d'une hausse, pas d'une baisse.

## Nouveaux modèles locaux et open-source

### Alibaba sort Qwen4-35B-A3B, un modèle MoE multimodal pour l'edge
- **Date de publication :** 04/12/2026
- **Résumé :** Alibaba (équipe Qwen) a publié en open-weight (licence Apache 2.0) Qwen4-35B-A3B, un modèle Mixture-of-Experts nativement multimodal (texte, image, vidéo) avec 35B de paramètres au total dont environ 3B actifs par token, et une fenêtre de contexte de 1 048 576 tokens. Les poids sont disponibles en BF16, FP8 et GGUF sur Hugging Face/ModelScope ; Alibaba affirme (chiffres non vérifiés indépendamment) qu'il égale les performances de son modèle Qwen3.8-Flash-Next bien plus volumineux.
- **Lien source :** https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/

### Google publie MedGemma 2, un modèle de santé ouvert basé sur Gemma 4
- **Date de publication :** 03/12/2026
- **Résumé :** Google a lancé MedGemma 2, des modèles ouverts (sous conditions d'accès Health AI Developer Foundations) pour la santé, disponibles en 26B MoE (4B actifs) et en 4B effectif (E4B) pour appareils. Nouveauté : appel d'outils médicaux natif (requêtes FHIR/SQL sur dossiers, calculs cliniques) et réponses ancrées sur des sources fournies. Google précise que ces modèles nécessitent validation avant tout usage clinique réel.
- **Lien source :** https://blog.google/innovation-and-ai/technology/health/medgemma-2/

### Ai2 publie Molmo 3, modèles vision-langage ouverts avec ancrage 3D
- **Date de publication :** 03/12/2026
- **Résumé :** Ai2 (Allen Institute for AI) a publié Molmo 3 en deux tailles ouvertes (4B et 8B), ajoutant l'ancrage spatial 3D, l'estimation de profondeur/orientation de surface et la segmentation native par rapport aux versions précédentes de Molmo. Les chiffres de performance comparés aux modèles concurrents sont fournis par Ai2 et non vérifiés de façon indépendante.
- **Lien source :** https://allenai.org/blog/molmo-learns-to-point-and-act

### Amazon publie Ergo, son premier modèle en poids ouverts, orienté ingénierie logicielle
- **Date de publication :** 01/12/2026
- **Résumé :** Amazon a publié Ergo, un modèle de raisonnement agentique en MoE (1,1 billion de paramètres au total, ~55 milliards actifs par token, contexte 1M tokens, toujours en mode raisonnement), sous licence ouverte permettant un usage commercial. Disponible sur Amazon Bedrock (1$/3$ par million de tokens entrée/sortie) et exécutable via SGLang/vLLM. Amazon revendique la première place parmi les modèles ouverts américains sur sept benchmarks de code qu'elle rapporte ; une couverture indépendante note que Kimi K3.1 Pro le devance encore sur 8 des 12 benchmarks cités par AWS.
- **Lien source :** https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/

### InfiX publie InfiX-V1, un modèle MoE ouvert de 209B de paramètres
- **Date de publication :** 01/12/2026
- **Résumé :** InfiX a publié InfiX-V1, un modèle Mixture-of-Experts avec 209B de paramètres au total et environ 14B actifs par token, entraîné via une méthode de croissance progressive de capacité ("PACE") sur 13,36 billions de tokens. Les auteurs revendiquent un dépassement de DeepSeek-V4-Flash-Base et MiMo-V2.5-Base, mais ces chiffres ne sont pas accompagnés de détails d'évaluation vérifiables et n'ont pas été validés de façon indépendante — à prendre avec prudence.
- **Lien source :** https://www.nocode.mba/ai-release-tracker/releases/infix-v1

## Miniaturisation, quantisation (GGUF, GPTQ, AWQ)

### Qwen4-35B-A3B livré avec des checkpoints GGUF officiels
- **Date de publication :** 04/12/2026
- **Résumé :** Dans le cadre de la sortie de Qwen4-35B-A3B (voir ci-dessus), Alibaba fournit directement des checkpoints quantisés en GGUF en plus des formats BF16/FP8, facilitant l'exécution locale du modèle MoE multimodal sur du matériel grand public.
- **Lien source :** https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/

## Hardware IA (NPU, puces, edge AI, Nvidia, Apple, Qualcomm)
Rien de daté et confirmé cette semaine. Les recherches sur Nvidia, Apple et Qualcomm n'ont renvoyé que du contenu ancien (2025 ou début/milieu 2026) ou des rumeurs non datées (ex. serveurs IA Apple M8 Ultra avec NVLink Fusion de Nvidia), donc écartées.

## Sorties majeures de modèles + benchmarks
Voir Amazon Ergo et Qwen4-35B-A3B ci-dessus (catégorie « open-source »), qui constituent les sorties de modèles les plus notables de la semaine avec revendications de benchmarks (non vérifiées indépendamment pour les deux).

## Tendances : agents autonomes, multimodaux, reasoning, MoE

### Ai2 publie MolmoWeb 2, agents web visuels ouverts
- **Date de publication :** 02/12/2026
- **Résumé :** Ai2 a publié MolmoWeb 2 en trois tailles ouvertes (4B, 9B, 27B), des agents de navigation web visuels conçus pour des tâches de navigateur plus longues que la version précédente. Positionné comme alternative ouverte aux agents web fermés d'OpenAI, Google et Anthropic.
- **Lien source :** https://allenai.org/blog/molmoweb

### Google lance Gemini 4 Live et Gemini 4 Live Translate
- **Date de publication :** 02/12/2026
- **Résumé :** Google a introduit Gemini 4 Live, un modèle audio temps réel avec option de raisonnement renforcé et vidéo proactive, ainsi que Gemini 4 Live Translate pour la traduction vocale en temps réel (démarrage plus rapide, réduction d'écho). S'inscrit dans la tendance multimodale temps réel pour les agents conversationnels.
- **Lien source :** https://leanopstech.com/blog/gemini-4-argon-carbon-price-increase/

### Ai2 publie DR Tulu 2, agent de recherche approfondie entraîné par renforcement
- **Date de publication :** 01/12/2026
- **Résumé :** Ai2 a publié DR Tulu 2, un agent ouvert de 4B de paramètres spécialisé en « recherche approfondie » (deep research), entraîné par apprentissage par renforcement pour enchaîner recherche web, synthèse et citation de sources.
- **Lien source :** https://www.nocode.mba/ai-release-tracker/2026/12

### Google DeepMind publie CellGemma, modèle ouvert pour prédire la réponse cellulaire aux médicaments
- **Date de publication :** 01/12/2026
- **Résumé :** Google DeepMind a publié CellGemma, un modèle ouvert basé sur Gemma 4 E4B destiné à prédire la réponse de cellules à des traitements médicamenteux, illustrant l'extension des modèles de fondation généralistes vers des usages scientifiques spécialisés.
- **Lien source :** https://www.nocode.mba/ai-release-tracker/2026/12

---

**Note méthodologique :** De nombreux résultats de recherche cette semaine provenaient d'agrégateurs secondaires non officiels, avec des informations parfois contradictoires ou non datées (ex. rumeurs non confirmées sur un hypothétique « GPT-6.2 », « Claude Fable 5.1 »/« Mythos 5.1 », ou sur un retard de pré-entraînement du prochain modèle frontière d'Anthropic). Ces éléments ont été écartés faute de confirmation par une source primaire datée. Les recherches sur les baisses de prix d'API, le hardware IA et les benchmarks d'agents n'ont pas produit de résultats fiables et datés dans la fenêtre des 7 derniers jours au-delà de ce qui est listé ci-dessus.
