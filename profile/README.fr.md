<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.png">
  <img alt="Twin Mountains Interactive — The Sleeping Twins" src="./assets/header-light.png" width="100%">
</picture>

<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <b>Français</b>
</p>

<p align="center">
  <a href="https://github.com/orgs/twinmtns/discussions"><img alt="Discussions" src="https://img.shields.io/badge/Discussions-participer-555555?style=for-the-badge&logo=github&logoColor=white&labelColor=141414"></a>
  <a href="mailto:git@twinmtns.com"><img alt="Contact" src="https://img.shields.io/badge/git%40twinmtns.com-contact-555555?style=for-the-badge&labelColor=141414"></a>
  <a href="https://github.com/twinmtns/.github/security/policy"><img alt="Politique de sécurité" src="https://img.shields.io/badge/S%C3%A9curit%C3%A9-politique-555555?style=for-the-badge&labelColor=141414"></a>
</p>

<h1 align="center">Twin Mountains Interactive</h1>

<p align="center">
  Un studio français indépendant de jeux vidéo, consacré aux expériences narratives<br>
  et aux technologies qui les rendent possibles.
</p>

> [!NOTE]
> Nous croyons aux jeux contemplatifs, ambitieux, singuliers et profondément humains. Nous construisons nos propres outils pour donner à ces idées l’espace nécessaire.

## Nos projets

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎮 Jeux</h3>
      <p>Des expériences narratives à travers différents genres, avec une attention portée aux univers et à la conception.</p>
      <p><sub>Premiers titres en développement. La suite quand les montagnes se réveilleront.</sub></p>
    </td>
    <td width="50%" valign="top" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/giantdream-dark.png">
        <img alt="Giantdream Engine" src="./assets/giantdream-light.png" width="320">
      </picture>
      <p align="left"><b>Giantdream Engine</b>, notre moteur de jeu en développement, conçu avec le rendu moderne et les mondes ambitieux en ligne de mire.</p>
    </td>
  </tr>
</table>

<details>
<summary><b>⚙️ Giantdream Engine en bref</b></summary>

<br>

| Domaine | Choix |
|---|---|
| **Langage** | C++ moderne (C++23), presets CMake, vcpkg |
| **Rendu** | Vulkan 1.4, shaders Slang |
| **Monde** | Entités-composants-systèmes avec EnTT, scènes en JSON |
| **Physique** | Jolt Physics |
| **Scripts** | Luau, avec rechargement à chaud |
| **Éditeur** | Dear ImGui, interface ancrable |
| **Plateformes** | Windows (principale) et Linux, via SDL3 |

</details>

<details>
<summary><b>🗺️ Feuille de route du moteur</b></summary>

<br>

- [x] **M0** — Mise en place du dépôt
- [x] **M1** — Fenêtre et premier triangle
- [x] **M2** — Maillages et caméra
- [x] **M3** — ECS et scènes
- [x] **M4** — Physique
- [x] **M5** — Audio
- [x] **M6** — Éditeur
- [x] **M7** — Scripts
- [ ] **M6b** — Refonte de l’éditeur &nbsp;· *en cours*
- [ ] **M8** — Rendu avancé : PBR, ombres, HDR, frame graph &nbsp;· *en cours*
- [ ] **M8b** — Ray tracing &nbsp;← *nous en sommes là*
- [ ] **M8c** — Géométrie virtuelle
- [ ] **M8d** — Mondes ouverts, d’environ 16 km de côté
- [ ] **M9** — Packaging

</details>

<details>
<summary><b>🛠️ Notre façon de travailler</b></summary>

<br>

- Chaque modification passe par une pull request, avec des commits signés et des fusions squash.
- L’intégration continue compile sous Windows et Linux avant que quoi que ce soit n’atteigne la branche principale.
- L’analyse de code, la détection de secrets et les alertes de dépendances tournent sur chaque dépôt.
- Nos conventions sont décrites dans le [guide de contribution](https://github.com/twinmtns/.github/blob/main/CONTRIBUTING.md).

</details>

## Nos travaux sur GitHub

Cette organisation réunit nos travaux d’ingénierie, outils et documentation. Les dépôts seront rendus accessibles lorsque les projets correspondants seront prêts. Les modalités d’accès et de licence sont définies pour chaque dépôt.

<details>
<summary><b>💬 Nous contacter</b></summary>

<br>

| Je veux… | Où aller |
|---|---|
| Poser une question ou proposer une idée | [Discussions](https://github.com/orgs/twinmtns/discussions) |
| Signaler une faille de sécurité | [Politique de sécurité](https://github.com/twinmtns/.github/security/policy), ou `git@twinmtns.com` avec l’objet `[SECURITY] <dépôt>` |
| Contacter le studio au sujet de notre code | [`git@twinmtns.com`](mailto:git@twinmtns.com) |

</details>

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-fr-dark.png">
    <img alt="Les montagnes rêvent aussi. Rêvez plus grand. — Giantdream Engine" src="./assets/footer-fr-light.png" width="100%">
  </picture>
</p>
