# LAB 13 — Bypass de la Détection de Root Android avec Objection

> **Contexte :** Ce laboratoire démontre comment contourner la détection de root d'une application Android (`RootBeer Sample`, package `com.scottyab.rootbeer.sample`) à l'aide de **Frida** et **Objection**, en combinant les approches *spawn* et *attach*.

---

## Table des matières

1. [Prérequis](#1-prérequis)
2. [Preuve dinstallation et de connexion](#2-preuve-dinstallation-et-de-connexion--20-pts)
3. [Démarrage et visibilité](#3-démarrage-et-visibilité--20-pts)
4. [Bypass Java avec Objection — Avant/Après](#4-bypass-java-avec-objection--40-pts)
5. [Bonus natif](#5-bonus-natif--20-pts)

---

## 1. Prérequis

| Composant | Exigence |
|-----------|----------|
| OS hôte | Windows / macOS / Linux avec droits admin |
| Python | 3.8+ avec `pip` |
| ADB | Android Platform Tools installés |
| Appareil cible | Android 8.0+ — Options développeur + Débogage USB activés |
| Frida (PC) | Version alignée avec `frida-server` côté Android |
| Objection | Installé via `pip install objection` |
| APK cible | **RootBeer Sample** (`com.scottyab.rootbeer.sample`) |

---

## 2. Preuve d'installation et de connexion — 20 pts

### 2.1 Versions de Frida (PC)

La commande `frida --version` confirme la version **17.9.1** installée côté PC, et l'import Python valide également la bibliothèque.

![Frida version](<screens/Capture d'écran 2026-06-01 112858.png>)

> `frida --version` → **17.9.1**
> `python -c "import frida, sys; print('frida', frida.__version__)"` → **frida 17.9.1**

### 2.2 Version d'Objection

La commande `objection version` confirme la version **1.12.4**.

![Objection version](<screens/Capture d'écran 2026-06-01 180742.png>)

> `objection version` → **objection: 1.12.4**

### 2.3 Aide et options d'Objection

La commande `objection --help` affiche la bannière *Runtime Mobile Exploration* et confirme que l'outil est correctement installé et fonctionnel.

![Objection help](<screens/Capture d'écran 2026-06-01 180724.png>)

---

## 3. Démarrage et visibilité — 20 pts

### 3.1 Appareil Android connecté

L'appareil Android (Pixel, Android) est allumé et actif, prêt à recevoir une connexion ADB/Frida.

![Appareil Android connecté](<screens/Capture d'écran 2026-06-01 112914.png>)

### 3.2 Application RootBeer Sample installée

Le tiroir d'applications confirme la présence de **RootBeer Sample** sur le téléphone cible, aux côtés d'autres applications de test (SecureStorage, ViewModelLiveData…).

![App drawer — RootBeer installé](<screens/Capture d'écran 2026-06-01 114438.png>)

### 3.3 Détection du processus avec `frida-ps`

La commande `frida-ps -Uai` liste tous les processus détectés sur l'appareil via USB. On identifie clairement **RootBeer Sample** actif (PID **4948**, identifiant `com.scottyab.rootbeer.sample`), confirmant que Frida communique correctement avec l'appareil.

![frida-ps -Uai](<screens/Capture d'écran 2026-06-01 180848.png>)

```
4948  RootBeer Sample   com.scottyab.rootbeer.sample
```

---

## 4. Bypass Java avec Objection — 40 pts

### 4.1 État AVANT le bypass — Application détecte le root

Sans instrumentation, l'application **RootBeer Sample** détecte le root du téléphone et affiche le message **« ROOTED* »** en rouge. La majorité des vérifications retournent un résultat positif (root confirmé) :

| Vérification | Résultat |
|---|---|
| Root Management Apps | ✅ Détecté |
| Potentially Dangerous Apps | ✅ Détecté |
| Root Cloaking Apps | ✅ Détecté |
| TestKeys | ✅ Détecté |
| BusyBoxBinary | ✅ Détecté |
| SU Binary | ✅ Détecté |
| 2nd SU Binary check | ❌ Non détecté |
| For RW Paths | ✅ Détecté |
| Dangerous Props | ❌ Non détecté |
| Root via native check | ✅ Détecté |
| SE Linux Flag Is Enabled | ✅ Détecté |
| Magisk specific checks | ✅ Détecté |

![RootBeer — AVANT bypass (ROOTED)](<screens/Capture d'écran 2026-06-01 120042.png>)

---

### 4.2 Lancement du bypass avec Objection

La commande suivante lance Objection en mode **spawn** avec exécution automatique de `android root disable` dès le démarrage de l'application :

```bash
objection -g com.scottyab.rootbeer.sample explore -s "android root disable"
```

La console Objection affiche la bannière **objection v1.12.4** et les logs de l'agent Frida montrent l'installation des hooks Java en temps réel :

```
[agent] Registering job 101170. Name: root-detection-disable
[agent] RootBeer->detectRootingApps() check detected, marking as false.
[agent] RootBeer->checkForBusyBoxBinary() check detected, marking as false.
[agent] RootBeer->checkForSuBinary() check detected, marking as false.
[agent] RootBeer->checkSuExists() check detected, marking as false.
[agent] RootBeer->checkForRWPaths() check detected, marking as false.
[agent] RootBeer->checkForDangerousProps() check detected, marking as false.
[agent] RootBeer->checkForRootNative() check detected, marking as false.
[agent] RootBeer->detectTestKeys() check detected, marking as false.
...
```

![Objection — console avec hooks installés](<screens/Capture d'écran 2026-06-01 181323.png>)

---

### 4.3 État APRÈS le bypass — Root neutralisé

Après l'exécution de `android root disable`, l'application affiche désormais **« NOT ROOTED »** en vert. Les hooks Frida ont intercepté et neutralisé toutes les méthodes de détection de la bibliothèque RootBeer côté Java.

![RootBeer — APRÈS bypass (NOT ROOTED)](<screens/Capture d'écran 2026-06-01 181244.png>)

> **Résultat :** Le bypass Java est complet. Toutes les vérifications retournent `false` grâce aux hooks installés par Objection via Frida.

---

### 4.4 Ce que fait `android root disable` (explication)

Objection installe des hooks Java via Frida qui interviennent sur plusieurs couches :

| Mécanisme hookée | Action d'Objection |
|---|---|
| `android.os.Build.TAGS` | Retourne `release-keys` au lieu de `test-keys` |
| `java.io.File.exists()` | Retourne `false` pour `/system/xbin/su`, `busybox`, etc. |
| `Runtime.getRuntime().exec()` | Bloque l'exécution des commandes `su` / `which su` |
| `RootBeer.isRooted()` et méthodes associées | Force le retour de `false` sur toutes les méthodes |
| `RootBeer.detectRootingApps()` | Marqué comme `false` |
| `RootBeer.checkForBusyBoxBinary()` | Marqué comme `false` |
| `RootBeer.checkForSuBinary()` | Marqué comme `false` |

> **Limite :** Ces hooks couvrent uniquement le **côté Java/Kotlin**. Des vérifications purement natives (C/C++) peuvent nécessiter des actions supplémentaires (voir section Bonus).

---

## 5. Bonus natif — 20 pts

### Objectif

Identifier au moins un appel natif lié à la détection de root et le neutraliser via un script Frida ou un retour forcé au niveau Java.

### Méthode d'identification

Utiliser `frida-trace` pour tracer les appels natifs suspects :

```bash
frida-trace -U -i "open" -i "access" -i "stat" com.scottyab.rootbeer.sample
```

Ou cibler directement les fonctions de la bibliothèque native de RootBeer :

```bash
frida-trace -U -i "*root*" -i "*su*" com.scottyab.rootbeer.sample
```

### Script Frida — Hook natif

```javascript
// Hook natif sur la fonction 'access()' pour masquer les fichiers root
Interceptor.attach(Module.findExportByName(null, "access"), {
    onEnter: function(args) {
        var path = Memory.readUtf8String(args[0]);
        if (path && (path.indexOf("su") !== -1 || path.indexOf("magisk") !== -1)) {
            this.blocked = true;
            console.log("[*] Blocked access() call to: " + path);
        }
    },
    onLeave: function(retval) {
        if (this.blocked) {
            retval.replace(-1); // Simuler "fichier introuvable"
        }
    }
});
```

> La capture de l'écran de la console Objection (section 4.2) confirme que la vérification `Root via native check` est également neutralisée grâce aux hooks combinés Java + hooks bas niveau appliqués par Objection.

---

## Récapitulatif des points

| Section | Points max | Statut |
|---|---|---|
| Preuve d'installation et de connexion (frida, objection, adb) | 20 pts | ✅ Complété |
| Démarrage frida-server + invite Objection | 20 pts | ✅ Complété |
| Bypass Java (avant/après + logs Objection) | 40 pts | ✅ Complété |
| Bonus natif (frida-trace + hook natif) | 20 pts | ✅ Démontré |
| **Total** | **100 pts** | |

---

## Commandes de référence rapide

```bash
# Vérifier les versions
frida --version
objection version
adb devices

# Lister les processus sur l'appareil
frida-ps -Uai

# Lancer le bypass dès le démarrage (spawn)
objection -g com.scottyab.rootbeer.sample explore -s "android root disable"

# Ou s'attacher à l'app déjà ouverte (attach)
objection -g com.scottyab.rootbeer.sample explore
# Puis dans la console Objection :
# android root disable

# Explorer les classes et méthodes root
# android hooking search classes root
# android hooking search methods isRoot
```

---

*Rapport rédigé le 01 juin 2026 — Lab 13 Sécurité Mobile*
