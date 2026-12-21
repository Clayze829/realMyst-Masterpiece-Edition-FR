# realMyst: Masterpiece Edition en français

![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square) ![Steam](https://img.shields.io/badge/Steam-1B2838?style=flat-square) ![GOG](https://img.shields.io/badge/GOG-86328A?style=flat-square) ![Clavier AZERTY](https://img.shields.io/badge/Clavier-AZERTY-125C58?style=flat-square)

Explorez l’île de Myst en français avec cette traduction non officielle de l’édition de 2014. Retrouvez les menus, le tutoriel, les indices, les journaux et des inscriptions en français, ainsi que des sous-titres et des voix françaises dans plusieurs scènes.

**Il vous faut une copie anglaise de realMyst: Masterpiece Edition sur Windows (Steam ou GOG).**

**Avant de télécharger** · [2 alertes sur 68 moteurs le 21 décembre 2026](#securite) · Faux positifs possibles, non confirmés.

[![Télécharger realMyst_FR.exe — 1.0 Bêta](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-realMyst__FR.exe%20%C2%B7%201.0%20B%C3%AAta-12645F?style=for-the-badge)](https://github.com/Clayze829/realMyst-Masterpiece-Edition-FR/releases/download/v1.0.0-beta.1/realMyst_FR.exe) [![VirusTotal — consulter le rapport](https://img.shields.io/badge/VirusTotal-Voir%20le%20rapport-965500?style=for-the-badge)](https://www.virustotal.com/gui/file/96106dd2fe5f8c6de5f2e57f20c8d6573057096b503d824a1d8588ab7e2da3c4/detection)

**[Page de téléchargement](https://github.com/Clayze829/realMyst-Masterpiece-Edition-FR/releases/tag/v1.0.0-beta.1)** · 177,6 Mio · [Vérifier le fichier](#empreinte) · [Installer](#installer) · [Désinstaller](#desinstaller)

Le cycle complet d’installation et de restauration a été testé sur GOG avec la 1.0 Bêta et sur Steam avec la 0.99d. Il reste à le confirmer sur Steam avec la 1.0 Bêta.

> This product contains trademarks and/or copyrighted works of Cyan. All rights reserved by Cyan. This product is not official and is not endorsed by Cyan.

## Avant et après

Les captures ont été prises en jeu pendant le développement. Le cadrage varie légèrement entre les deux langues.

| Carte de la tour · anglais | Carte de la tour · français |
| --- | --- |
| ![Tower Rotation](images/tour-en.webp) | ![Rotation de la tour](images/tour-fr.webp) |

<details>
<summary>Voir le générateur et l’imageur (indices d’énigmes)</summary>

| Version anglaise | Version française |
| --- | --- |
| ![Cadrans du générateur en anglais](images/generateur-en.webp) | ![Tension, tension de la fusée et interrupteurs du générateur](images/generateur-fr.webp) |
| ![Réglages de l’imageur en anglais](images/imageur-en.webp) | ![Réglages de l’imageur dimensionnel en français](images/imageur-fr.webp) |

</details>

## Où trouver l’installateur ?

Sur la [page de la préversion](https://github.com/Clayze829/realMyst-Masterpiece-Edition-FR/releases/tag/v1.0.0-beta.1), ouvrez **Assets**, sélectionnez `realMyst_FR.exe` (177,6 Mio) puis [vérifiez son empreinte](#empreinte) avant de le lancer. Le ZIP du code source de GitHub ne contient pas l’installateur.

![Choix entre les dossiers Steam et GOG dans la liste des installations](images/selection.webp)

*Sélection du dossier dans la bêta 0.99e. Pour une copie manuelle, utilisez Parcourir.*

## Notes de version — 1.0 Bêta

Cette première bêta 1.0 regroupe les améliorations testées au fil des versions 0.99.

- **Installation** — Un seul exécutable pour Windows avec la traduction intégrée. Si plusieurs copies sont présentes, choisissez celle à traduire avant de lancer la vérification.
- **Déplacements** — En mode libre, la case **Clavier AZERTY** bascule entre ZQSD et WASD. Le schéma des touches et les indications du tutoriel suivent votre choix.
- **Dialogues** — Les livres rouge et bleu disposent de sous-titres français. La durée de certaines séquences a été ajustée pour mieux synchroniser les lèvres avec les voix françaises.
- **Restauration** — L’installateur conserve les fichiers originaux. En cas de fichier inconnu, vérifiez le dossier indiqué avant de poursuivre et conservez la sauvegarde.

<a id="securite"></a>

## Sécurité et transparence

Le 21 décembre 2026, [VirusTotal](https://www.virustotal.com/gui/file/96106dd2fe5f8c6de5f2e57f20c8d6573057096b503d824a1d8588ab7e2da3c4/detection) affichait **2 alertes sur 68 moteurs** pour `realMyst_FR.exe` (1.0 Bêta). L’empreinte SHA-256 du rapport correspond à celle de l’installateur publié. Les résultats peuvent évoluer.

| Moteur | Verdict affiché |
| --- | --- |
| Arctic Wolf | `Unsafe` |
| McAfee Scanner | `Ti!96106DD2FE5F` |

**Pourquoi envisageons-nous des faux positifs ?** L’[analyse du comportement](https://www.virustotal.com/gui/file/96106dd2fe5f8c6de5f2e57f20c8d6573057096b503d824a1d8588ab7e2da3c4/behavior) montrait que l’installateur recherchait le jeu dans le dossier GOG et consultait la clé de registre de Steam. Ces opérations correspondent à la détection des installations. Le rapport disponible ne signalait aucune communication réseau pendant cette exécution.

Certaines analyses étaient encore en cours. Rien ne confirmait que le test avait couvert toute l’installation. Ces observations ne permettent donc ni d’expliquer les deux alertes ni de garantir l’innocuité du fichier. Nous n’avons reçu aucune confirmation de faux positif de la part des deux éditeurs.

**Si votre antivirus signale le fichier, suspendez l’installation et gardez vos protections actives.** Vous pouvez signaler l’alerte dans [Issues](https://github.com/Clayze829/realMyst-Masterpiece-Edition-FR/issues) avec le nom du moteur, le verdict exact et l’empreinte du fichier, sans données personnelles.

<a id="empreinte"></a>

## Vérifier le téléchargement sous Windows

Le rapport de contrôle Windows de la bêta 1.0 indique une taille de **186 225 664 octets** pour `realMyst_FR.exe`. Son empreinte SHA-256 figure aussi dans [realMyst_FR.exe.sha256](realMyst_FR.exe.sha256).

```text
96106dd2fe5f8c6de5f2e57f20c8d6573057096b503d824a1d8588ab7e2da3c4
```

Ouvrez PowerShell dans le dossier contenant `realMyst_FR.exe` et lancez cette commande avant l’installation.

```powershell
(Get-FileHash -LiteralPath '.\realMyst_FR.exe' -Algorithm SHA256).Hash
```

Comparez les 64 caractères obtenus avec l’empreinte ci-dessus, sans tenir compte des majuscules. Si les valeurs diffèrent, ne lancez pas le programme. Une empreinte identique confirme que les fichiers correspondent, sans garantir à elle seule leur provenance.

<a id="installer"></a>

## Installer la traduction

1. Fermez le jeu et quittez complètement Steam et GOG Galaxy, puis lancez `realMyst_FR.exe`. La traduction est intégrée. Vous n’avez besoin d’aucune archive supplémentaire.
2. Choisissez la copie Steam ou GOG dans la liste. Aucun dossier n’est présélectionné. Si votre copie est absente, utilisez **Parcourir** pour choisir le dossier contenant `realMyst.exe`.
3. Cliquez sur **Vérifier**. La barre à 100 % indique la fin du contrôle. La ligne **0 / 252 FR** indique que le jeu est en anglais.
4. Vérifiez l’espace disponible, cliquez sur **Installer** et attendez **252 / 252 FR** avant de lancer le jeu.

Conservez le dossier `Sauvegarde_realMyst_FR_86` créé dans le dossier du jeu. Il contient les originaux nécessaires à la restauration. Deux copies du jeu peuvent partager la même progression.

## Choisir le clavier

Dans les réglages du jeu, cochez **Clavier AZERTY** pour utiliser **ZQSD** en déplacement libre. Décochez cette case pour revenir au **QWERTY** et aux touches **WASD**. Les pictogrammes et le tutoriel suivent la disposition choisie. Le jeu mémorise ce choix sans modifier le clavier de Windows.

<a id="desinstaller"></a>

## Revenir à la version anglaise

Fermez le jeu et quittez complètement Steam et GOG Galaxy. Relancez le même installateur, sélectionnez la même copie, cliquez sur **Vérifier**, puis sur **Désinstaller** lorsque le compteur indique **252 / 252 FR**. Attendez **0 / 252 FR**. En cas d’erreur, conservez la sauvegarde et consultez **Journal** avant toute nouvelle tentative.

## Ce qui a été testé

| Édition Windows | Version du patch | Essais confirmés |
| --- | --- | --- |
| Steam, build 3136950 | 0.99d | Installation, lancement en français, désinstallation et relance en anglais |
| GOG | 0.99 | Installation, journal et retour en anglais |
| GOG | 0.99c | Case AZERTY, déplacements et pictogrammes |
| GOG, copie de test | 0.99d | Installation sur la base anglaise vérifiée |
| GOG, copie de test | 0.99e | Sélection manuelle, vérification, désinstallation et réinstallation |
| Steam et GOG | 0.99e | Détection simultanée des deux installations |
| GOG, copie de test | 1.0 Bêta | Génération sous Windows, vérification, désinstallation (0/252 FR), réinstallation (252/252 FR) et lancement du jeu en français |

Les 252 chemins contrôlés sur cette version Steam correspondent à la référence anglaise GOG. Le compteur vérifie les fichiers. La 1.0 Bêta reprend le kit 0.99d et le mécanisme de restauration 0.99e. Sur Steam, le cycle complet a été testé avec la 0.99d. Il reste à le reproduire avec l’exécutable 1.0. La vérification de toutes les scènes et fins en jeu reste à terminer.

## Pourquoi certaines vidéos ralentissent-elles légèrement ?

Certaines répliques françaises durent plus longtemps que les mouvements des lèvres dans la vidéo originale. Quelques séquences ont été légèrement ralenties pour rapprocher l’image et les voix. La vitesse de déplacement reste inchangée. Si vous constatez des saccades pendant l’exploration, précisez le lieu et l’action en cours.

## Signaler un problème

Dans **Issues**, choisissez **New issue** puis **Signaler une anomalie**. Précisez l’édition (Steam ou GOG), le lieu, les étapes et la version du patch. Pour une réplique, indiquez le personnage et le moment où le problème survient. Masquez vos données personnelles et gardez les révélations hors du titre.

## Crédits

- **Clayze829** — coordination du projet et essais sur Windows.
- **Cyan** — création du jeu original.
- **Mystpedia** — transcriptions utilisées pour la relecture des dialogues d’[Achenar](https://www.mystpedia.net/mystpedia/index.php?title=Achenar_Paroles_Myst_1) et de [Sirrus](https://www.mystpedia.net/mystpedia/index.php?title=Sirrus_Paroles_Myst_1).
- **ChatGPT** — assistance technique et rédaction.
