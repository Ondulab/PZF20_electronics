# Simulation (KiCad + ngspice)

Ce dépôt contient une version du schéma dédiée à la simulation ngspice.

## Fichiers ajoutés

- `piezo-jfet-sim.kicad_sch` : copie du schéma avec directives SPICE.
- `spice/LSK170.lib` : modèle `.model` pour LSK170A (+ alias LSK170B identique, à affiner si besoin).
- `spice/LSK489.lib` : modèle `.model` pour LSK489A.

## Lancer la simulation dans KiCad

1. Ouvrir le projet `piezo-jfet.kicad_pro`.
2. Ouvrir le schéma **`piezo-jfet-sim.kicad_sch`**.
3. Ouvrir l’outil **Simulator** (ngspice intégré).
4. Lancer d’abord une analyse **Operating Point** (`.op`) puis l’analyse **AC** (directive déjà dans la feuille).

> Note: si tu vois des erreurs de type `ivlng.so / ivlng.vpi couldn't be loaded` ou des messages `symbol not found`, c’est généralement un **problème d’installation KiCad/ngspice** (code-models/Verilog-A) et pas le schéma.

## Dépannage (erreurs fréquentes)

### 0) Noms de nets KiCad vs noms de nets ngspice (le piège du préfixe `/`)

Dans ce projet, KiCad exporte certains nets vers ngspice avec un **préfixe hiérarchique** (ex: `/piezo_p`, `/xlr_p`).

➡️ Conséquence : si tu ajoutes une directive SPICE qui référence `PIEZO_P` mais que le net réel s’appelle `/PIEZO_P`, ngspice considère que ce sont **deux nœuds différents** → risque de `singular matrix` (nœud flottant).

✅ Solution : dans le banc de test (bloc texte SPICE), utiliser exactement les noms vus par ngspice, par ex. `/Piezo_P` et `/Piezo_N`.

### 1) `Not enough parameters` sur `.model`

Si ngspice est en mode compatibilité LTspice, il est parfois sensible à la mise en forme multi-lignes des `.model`.

➡️ Les fichiers `spice/LSK170.lib` et `spice/LSK489.lib` ont été reformattés pour garder les `.model` **sur une seule ligne**.

### 2) `ivlng.so / ivlng.vpi couldn't be loaded` / `_Get_ng_vvp` symbol not found

Ça indique que KiCad essaie de charger des **code models** (ivlng) qui ne sont pas compatibles avec ta version d’ngspice embarquée.

Contournements possibles :

- Mettre à jour KiCad vers une version où ngspice + plugins sont cohérents.
- Essayer de désactiver les code-models / Verilog-A (si option présente dans les préférences du simulateur).
- Contournement robuste : **exporter la netlist SPICE** et lancer ngspice en ligne de commande.

Exemple (à adapter selon ton KiCad) :

```bash
ngspice -b -o sim.log ton_fichier.cir
```

> Sur macOS, `ngspice` n’est pas forcément installé dans le PATH. Tu peux :
> - l’installer via Homebrew : `brew install ngspice`
> - ou utiliser l’instance ngspice embarquée par KiCad via l’interface Simulator.

### 3) `Warning: can't find the initialization file spinit.`

Souvent non bloquant. Si besoin, tu peux créer un fichier `~/.spiceinit` (ou `~/.ngspiceinit` selon la config) pour configurer ngspice.

## Où regarder (probes)

Ce schéma n’a pas encore de labels de net explicites (pour éviter de toucher au schéma PCB), donc pour repérer les sorties :

- **outp** : nœud autour de la coordonnée **(95.885, 77.47)**
- **outn** : nœud autour de la coordonnée **(51.435, 77.47)**

## Banc de test (réaliste, déjà ajouté)

Le fichier `piezo-jfet-sim.kicad_sch` contient désormais un **banc de test complet** (via directives SPICE dans un bloc texte du schéma) :

- Alimentation phantom : `Vphantom` = 48 V
- Injection phantom standard : `Rph_p` et `Rph_n` = 6.81k vers les deux lignes
- Charge différentielle : `Rload` entre OUTP et OUTN
- Références DC anti-nœuds flottants : `Rleak_p` et `Rleak_n` = 1 GΩ vers GND
- Modèle piezo simplifié : 2× capacités `Cpiezo_*` vers GND + excitation différentielle `Vinp/Vinn` (AC)

Paramètres modifiables dans le bloc SPICE :

- `VIN` : amplitude d’excitation (AC) par côté
- `CPIEZO` : capacité équivalente du piezo (par côté)
- `RLOAD` : charge différentielle
- `VPH` : tension phantom (48 V)
- `RPH` : résistances phantom (6.81k)
- `RLEAK` : résistances de fuite (1G)

## Note sur les modèles

Les champs `Sim.*` (via **Properties → Simulation Model…**) doivent être configurés sur les composants actifs.
Dans ton cas :

- Q1 : `spice/LSK170.lib` / `LSK170B`
- Q21/Q22 : `spice/LSK489.lib` / `LSK489A`
- D1/D2 : `spice/ZMM1.subckt` / `ZMM1`

Si tu veux que je le rende 100% fonctionnel dans KiCad (sans erreurs `__q2`), je peux :

- soit te donner les réglages exacts à entrer dans l’UI (Q1 = `LSK170B` type NJFET, Q2 = deux JFETs `LSK489A`, D1/D2 = sous-circuit `ZMM1` ou diode),
- soit restructurer le schéma de simulation (remplacer le dual JFET par deux symboles JFET simples) pour que l’association de modèle soit plus simple.
