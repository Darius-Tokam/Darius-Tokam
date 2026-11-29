# Darius Tokam

Je construis des outils qui montrent ce qu'un agent IA fait, l'aident à poser les bonnes questions et relisent son travail.

Mes projets open source sont ici et chez [Arivex](https://github.com/Arivex-ca). Choisis-en un, essaie-le et dis-moi où il coince.

[Portfolio](https://tokamdarius.ca) · [LinkedIn](https://www.linkedin.com/in/darius-tokam-1677b72a7/) · [English](README.md)

## Une sélection de mes projets

### 01 / [MascotForge](https://github.com/Arivex-ca/mascotforge)

**Donne à ton agent un visage qui montre ce qu'il fait.**

Un spinner donne peu d'informations. MascotForge permet de concevoir une mascotte animée, de relier ses états à ton agent et d'exporter un composant web. Les styles blob et 3D fonctionnent dans le navigateur sans clé API. La génération de vidéos IA est une option payante distincte.

<a href="https://arivex-ca.github.io/mascotforge/">
  <img src="https://raw.githubusercontent.com/Arivex-ca/mascotforge/main/docs/media/demo.gif" alt="Démo MascotForge : un renard, un serpent, un blob et un robot animés selon les états de l'agent" width="800">
</a>

[Essayer le playground](https://arivex-ca.github.io/mascotforge/) · [Voir la vidéo complète](https://arivex-ca.github.io/mascotforge/media/demo-video.mp4) · [Code et intégration](https://github.com/Arivex-ca/mascotforge#for-agents)

### 02 / [superSkill](https://github.com/Darius-Tokam/superSkill)

**Poser les bonnes questions avant de commencer à coder.**

Des skills pour clarifier une demande par rounds de questions, préciser un prompt de code et retirer le remplissage des textes générés. Je les adapte et les regroupe pour les agents de code, avec les [crédits aux auteurs d'origine](https://github.com/Darius-Tokam/superSkill#crédits).

Après l'installation, lance la conversation avec :

```text
/superskill:cuisine-moi
Je veux construire une nouvelle fonctionnalité. Aide-moi à trancher les décisions d'abord.
```

[Installer pour ton agent](https://github.com/Darius-Tokam/superSkill#installer) · [Voir les skills](https://github.com/Darius-Tokam/superSkill/tree/main/skills)

### 03 / [ai-packs](https://github.com/Darius-Tokam/ai-packs)

**Confier un travail précis à un agent, avec une méthode qu'il peut répéter.**

Des plugins Claude Code et des workflows n8n pour relire une branche, rechercher la cause d'un déploiement raté ou préparer des brouillons de relance.

Commence par [pr-squad](https://github.com/Darius-Tokam/ai-packs/tree/main/claude/pr-squad) : huit rôles de revue couvrent les secrets, les dépendances, les migrations, le périmètre, les tests, les bugs, les requêtes et la description de PR.

```bash
claude plugin marketplace add Darius-Tokam/ai-packs
claude plugin install pr-squad@ai-packs
```

Lance ensuite `/pr-squad:ship` dans ton projet.

[Voir les packs](https://github.com/Darius-Tokam/ai-packs) · [Lire le rapport de test de pr-squad](https://github.com/Darius-Tokam/ai-packs/blob/main/claude/pr-squad/test/RESULTS.md)

---

Tu as trouvé un bug ou utilisé un de ces outils dans ton projet ? Ouvre une issue dans son dépôt. Précise le résultat attendu, ce qui s'est passé et comment le reproduire.
