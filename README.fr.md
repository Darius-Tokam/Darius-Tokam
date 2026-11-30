<p align="center">
  <img src="assets/header.svg?v=arivex-1" alt="Darius Tokam : agents IA, interfaces et outils pour développeurs" width="100%">
</p>

<p align="center">
  <a href="https://tokamdarius.ca"><b>Portfolio ↗</b></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/darius-tokam-1677b72a7/"><b>LinkedIn ↗</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/Arivex-ca"><b>Arivex ↗</b></a> &nbsp; / &nbsp;
  <a href="README.md"><b>English</b></a>
</p>

<br>

Je construis des outils qui montrent ce qu'un agent IA fait, l'aident à poser les bonnes questions et relisent son travail.

Mes projets open source sont ici et chez [Arivex](https://github.com/Arivex-ca). Choisis-en un, essaie-le et dis-moi où il coince.

## Une sélection de mes projets

### 01 / [MascotForge](https://github.com/Arivex-ca/mascotforge)

**Donne à ton agent un visage qui montre ce qu'il fait.**

MascotForge permet de concevoir une mascotte animée, de relier ses états à ton agent et d'exporter un composant web. Les styles blob et 3D fonctionnent dans le navigateur sans clé API. La génération de vidéos IA est une option payante distincte.

<a href="https://arivex-ca.github.io/mascotforge/">
  <img src="https://raw.githubusercontent.com/Arivex-ca/mascotforge/main/docs/media/demo.gif" alt="Démo MascotForge : un renard, un serpent, un blob et un robot animés selon les états de l'agent" width="100%">
</a>

[Essayer le playground](https://arivex-ca.github.io/mascotforge/) · [Voir la vidéo complète](https://arivex-ca.github.io/mascotforge/media/demo-video.mp4) · [Code et intégration](https://github.com/Arivex-ca/mascotforge#for-agents)

<br>

### 02 / [superSkill](https://github.com/Darius-Tokam/superSkill)

**Poser les bonnes questions avant de commencer à coder.**

Des skills pour clarifier une demande par rounds de questions, préciser un prompt de code et retirer le remplissage des textes générés. Je les adapte et les regroupe pour les agents de code, avec les [crédits aux auteurs d'origine](https://github.com/Darius-Tokam/superSkill#crédits).

<a href="https://github.com/Darius-Tokam/superSkill">
  <img src="assets/superskill-workflow.svg?v=arivex-1" alt="Méthode superSkill : ton idée, des questions, puis un plan validé ensemble" width="100%">
</a>

<details>
<summary><b>Lancer une conversation</b></summary>

Après l'installation, lance la conversation avec :

```text
/superskill:cuisine-moi
Je veux construire une nouvelle fonctionnalité. Aide-moi à trancher les décisions d'abord.
```

</details>

[Installer pour ton agent ↗](https://github.com/Darius-Tokam/superSkill#installer) · [Voir les skills](https://github.com/Darius-Tokam/superSkill/tree/main/skills)

<br>

### 03 / [ai-packs](https://github.com/Darius-Tokam/ai-packs)

**Confier un travail précis à un agent, avec une méthode qu'il peut répéter.**

Des plugins Claude Code et des workflows n8n pour relire une branche, rechercher la cause d'un déploiement raté ou préparer des brouillons de relance.

Commence par [pr-squad](https://github.com/Darius-Tokam/ai-packs/tree/main/claude/pr-squad) : huit rôles de revue couvrent les secrets, les dépendances, les migrations, le périmètre, les tests, les bugs, les requêtes et la description de PR.

<a href="https://github.com/Darius-Tokam/ai-packs/tree/main/claude/pr-squad">
  <img src="assets/ai-packs-workflow.svg?v=arivex-1" alt="Méthode pr-squad : ta branche, huit rôles de revue, puis un verdict GO, FIX FIRST ou STOP" width="100%">
</a>

<details>
<summary><b>Installer et lancer pr-squad</b></summary>

```bash
claude plugin marketplace add Darius-Tokam/ai-packs
claude plugin install pr-squad@ai-packs
```

Lance ensuite `/pr-squad:ship` dans ton projet.

</details>

[Voir les packs ↗](https://github.com/Darius-Tokam/ai-packs) · [Lire le rapport de test de pr-squad](https://github.com/Darius-Tokam/ai-packs/blob/main/claude/pr-squad/test/RESULTS.md)

---

Tu as trouvé un bug ou utilisé un de ces outils dans ton projet ? Ouvre une issue dans son dépôt. Précise le résultat attendu, ce qui s'est passé et comment le reproduire.
