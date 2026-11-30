# Veille IA brute — semaine du 2026-11-30

Période couverte : 23/11/2026 → 30/11/2026. Seules les actualités dont la date de publication a pu être clairement identifiée dans cette fenêtre sont retenues. Plusieurs catégories demandées (baisses de prix d'API, nouveaux modèles locaux/open-source, quantisation, hardware IA) n'ont pas produit de résultat vérifiable et daté avec certitude dans les 7 derniers jours — elles sont donc laissées vides plutôt que remplies avec du contenu ancien ou non confirmé (ex. GPT-6.2 Astra/Sol, sorti le 17/11/2026, est hors fenêtre ; une rumeur de modèle "GLM-5.4" n'a pas pu être confirmée auprès de sources primaires et a été écartée).

## Baisses de prix de modèles / API
Rien de daté et confirmé cette semaine.

## Nouveaux modèles locaux et open-source
Rien de daté et confirmé cette semaine.

## Miniaturisation, quantisation (GGUF, GPTQ, AWQ)
Rien de daté et confirmé cette semaine.

## Hardware IA (NPU, puces, edge AI, Nvidia, Apple, Qualcomm)
Rien de daté et confirmé cette semaine. (La restriction d'export de puces Nvidia vers l'Asie du Sud-Est est datée du 17/11/2026, donc hors fenêtre des 7 derniers jours.)

## Sorties majeures de modèles + benchmarks
Rien de daté et confirmé cette semaine répondant strictement à ce critère (hors tendances listées ci-dessous).

## Tendances : agents autonomes, multimodaux, reasoning, MoE

### Google rend ses serveurs MCP Workspace disponibles en général
- **Date de publication :** 24/11/2026
- **Résumé :** Google a annoncé la disponibilité générale de ses serveurs MCP (Model Context Protocol) hébergés pour Workspace, permettant aux agents IA cloud/web de se connecter à Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat et Tasks via des outils préconstruits renvoyant des résumés synthétisés plutôt que des données brutes (réduction des coûts en tokens et de la latence). Confirmations utilisateur intégrées, journalisation d'audit et contrôles admin sont inclus ; à partir du 01/02/2027, les agents devront passer par ces serveurs MCP ou la CLI Workspace plutôt que par les API REST classiques.
- **Lien source :** https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html

### OpenAI et Cisco publient Shirudo, un runtime open-source pour protéger les systèmes Linux en production
- **Date de publication :** 23/11/2026
- **Résumé :** OpenAI et Cisco ont lancé Shirudo, un runtime open-source (licence BSD 2-Clause) qui utilise eBPF pour appliquer des "boucliers" temporaires bloquant le comportement spécifique exploité par une faille, sans redémarrage du service, pendant que les correctifs sont testés. Les boucliers sont signés cryptographiquement et vérifiés via un module TPM ; un test a montré qu'un bouclier généré par l'agent Codex d'OpenAI a bloqué une tentative d'exploitation visant Elasticsearch.
- **Lien source :** https://openai.com/index/introducing-shirudo/

### GPT-6 démontre des capacités intrinsèques de conception de protéines
- **Date de publication :** 24/11/2026
- **Résumé :** OpenAI rapporte que ses modèles GPT-6 peuvent concevoir des formes de protéines et des séquences d'acides aminés par raisonnement et génération de code, sans appel à des modèles biologiques spécialisés dédiés à la conception. Lors de tests en laboratoire avec le partenaire Onava, certaines protéines conçues par GPT-6.2 se sont liées à leurs cibles prévues, même si des modèles spécialisés restent utiles pour la génération de séquences et la sélection de candidats ; OpenAI reconnaît des faiblesses, notamment pour prédire une structure protéique complète à partir de la seule séquence.
- **Lien source :** https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/

### Des amateurs utilisent Codex et l'agent Astra d'OpenAI pour chercher des exoplanètes
- **Date de publication :** 24/11/2026
- **Résumé :** OpenAI a publié un article sur deux astronomes amateurs, Kevin Bond et Ethan Byrd, qui ont utilisé Codex et l'agent de raisonnement Astra pour analyser des données publiques de télescopes (Kepler notamment) à la recherche de baisses de luminosité stellaire signalant d'éventuelles exoplanètes. Bond a examiné environ 100 000 étoiles et Byrd environ 19 millions ; les candidats les plus prometteurs ont été transmis à des astronomes professionnels, la confirmation pouvant prendre des mois, voire des années.
- **Lien source :** https://openai.com/index/searching-for-distant-planets-with-astra/

---

**Note méthodologique :** Plusieurs résultats de recherche cette semaine provenaient d'agrégateurs secondaires peu fiables ou contenaient des dates contradictoires (ex. une annonce "GLM-5.4" de Z.ai datée du 23/11/2026 selon un agrégateur, mais introuvable sur les sources officielles z.ai au moment de la vérification ; des annonces Anthropic sur des "artefacts en app de bureau" et des "Skills via MCP" datées du 24/11/2026 qui n'apparaissent pas sur anthropic.com/news). Ces éléments non confirmés ont été exclus de cette veille conformément à la règle de fraîcheur et de fiabilité.
