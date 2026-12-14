# Veille IA brute - semaine du 2026-12-14

Période couverte : 07/12/2026 - 14/12/2026 (run effectué le 14/12/2026).

## Sorties majeures de modèles + benchmarks

### Nano Banana 3 (Google DeepMind)
- **Date de publication trouvée** : 08/12/2026
- **Résumé** : Google lance Nano Banana 3, son modèle d'image le plus précis à ce jour, intégré à Gemini. Il permet l'édition d'un objet isolé sans toucher au reste de la scène (sélection par tap, doodle ou texte), la décomposition d'une image en calques (fond, objets, texte) et l'upscaling jusqu'à 8K. Déploiement mondial dans l'app Gemini, Search, Google AI Studio et l'API Gemini payante ; chaque image porte un watermark SynthID et des Content Credentials C2PA.
- **Lien source** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/

### GPT-6.3 Astra (OpenAI)
- **Date de publication trouvée** : 11/12/2026
- **Résumé** : OpenAI lance GPT-6.3 Astra avec perception native audio/vidéo et un "mode persistant" pouvant travailler plusieurs heures (parfois plus de 24h) sur une même tâche dans Codex et l'API Responses. Disponible dans ChatGPT, Codex (plans payants) et via l'API (`gpt-6.3-astra`) ; prix API inchangé par rapport à GPT-6.2 Astra (8$/40$ par million de tokens in/out). OpenAI revendique un score supérieur à Claude Fable 5.2 et Gemini 4 Neon sur Terminal-Bench 4.1 ; Artificial Analysis le classe #2 de son Intelligence Index, un point derrière Fable 5.2 (à vérifier, chiffres en partie fournis par l'éditeur).
- **Lien source** : https://openai.com/index/introducing-gpt-6-3-astra/

### HappyWan (Alibaba)
- **Date de publication trouvée** : 07-08/12/2026 (sources divergentes sur le jour exact)
- **Résumé** : Alibaba lance HappyWan, un modèle de génération vidéo capable de produire jusqu'à 45 secondes de vidéo en un seul passage (contre 30s pour Wan 3.0), avec jusqu'à 70 entrées multimodales de référence, montage précis par timestamp et dialogue multilingue synchronisé. Disponible via Alibaba Cloud Model Studio et Higgsfield ; une version plus rapide "happywan-prime" existe également.
- **Lien source** : https://equalocean.com/news/2026120822452-alibaba-rolls-out-happywan-video-model-clips-up-45-seconds

## Nouveaux modèles locaux et open-source

### Atlantic 27B 1.0 et Atlantic Lite 4B 1.0 (Krummholz AI)
- **Date de publication trouvée** : 07/12/2026
- **Résumé** : Krummholz AI publie deux modèles texte+image en poids ouverts sous licence Apache 2.0 : Atlantic 27B 1.0 (avec un kit de recherche web intégré, conçu pour chercher des preuves et s'abstenir en cas d'incertitude) et Atlantic Lite 4B 1.0, une version légère visée pour téléphones et laptops. Informations issues principalement d'un tracker tiers (nocode.mba), la page officielle Hugging Face n'a pas pu être vérifiée directement.
- **Lien source** : https://www.nocode.mba/ai-release-tracker/releases/atlantic-27b-1-0

### ZAYA1.5-8B-Diffusion (Zyphra)
- **Date de publication trouvée** : 10/12/2026
- **Résumé** : Zyphra publie un modèle de langage à diffusion en poids ouverts (Apache 2.0, Hugging Face) orienté code et usage agentique : architecture MoE avec 8,8B de paramètres totaux (1,3B actifs), décodage par diffusion masquée puis vérification autorégressive en une passe, revendiqué jusqu'à 2,1x plus rapide. Scores rapportés : 61,1% sur SWE-bench Verified et 58,3% sur SWE-bench Pro v2 (derrière Laguna XS 2.1 à 77,4%).
- **Lien source** : https://www.marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release

## Baisses de prix de modèles / API

### Muse Ember 1.1 (Meta)
- **Date de publication trouvée** : 08-09/12/2026
- **Résumé** : Meta publie une mise à jour de son petit modèle propriétaire (poids fermés, contrairement à Muse Glimmer/Muse Spark Open) à 0,07$/million de tokens en entrée et 0,35$/million en sortie, soit environ 30% moins cher que Muse Ember 1.0. Gratuit jusqu'au 15/12/2026 23h59 PT. Positionné par Meta comme "sous-agent" piloté par un modèle plus large ; taux de non-hallucination rapporté de 75,8% sur AA-Omniscience (~24% d'hallucinations).
- **Lien source** : https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half

## Tendances : agents autonomes, multimodaux, reasoning, MoE

### Claude Duet sort de preview de recherche (Anthropic)
- **Date de publication trouvée** : 10/12/2026 (information rapportée par une seule source secondaire, à confirmer)
- **Résumé** : L'agent proactif de Claude, capable de surveiller des outils connectés (email, agenda) et d'agir sans sollicitation directe, quitterait sa phase de recherche et deviendrait disponible sans liste d'attente dans plus de 150 pays pour les abonnés Pro, Max, Ultra et Team (bascule Team prévue le 17/12).
- **Lien source** : https://letsdatascience.com/news/anthropic-takes-claude-duet-out-of-research-preview-295b501b

## Miniaturisation, quantisation (GGUF, GPTQ, AWQ)

Rien de significatif et clairement daté de cette semaine (07-14/12/2026) n'a été trouvé.

## Hardware IA (NPU, puces, edge AI, Nvidia, Apple, Qualcomm)

Rien de significatif et clairement daté de cette semaine (07-14/12/2026) n'a été trouvé.

---

**Note méthodologique** : plusieurs informations larges de cette semaine (ex. Amazon Ergo, Qwen4-35B-A3B, MiniMax M4, GLM-5.4) ont été exclues car publiées début décembre 2026 (1er-4/12), donc hors de la fenêtre des 7 derniers jours. Les dates indiquées ci-dessus proviennent de presse spécialisée et d'agrégateurs ; certaines (marquées comme telles) reposent sur une seule source et restent à confirmer.
