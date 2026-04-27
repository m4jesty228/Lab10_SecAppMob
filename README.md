# 🔬 Lab — Installation et Configuration de Frida (Android)

> **Environnement :** Windows 11 · Python 3.14 · Frida 17.9.1 · Android Emulator (x86_64) · Android Studio

---

## Introduction

Ce lab a pour objectif de mettre en place un environnement complet d'instrumentation dynamique avec **Frida**, un outil de référence en reverse engineering et en sécurité mobile. Il couvre l'installation du client Frida sur Windows, le déploiement de `frida-server` sur un émulateur Android, l'injection d'un script JavaScript minimal dans un processus Android, ainsi que le diagnostic d'erreurs courantes.

Frida permet d'injecter du code JavaScript dans des processus natifs ou Java en cours d'exécution, sans modifier le binaire de l'application cible. C'est un outil essentiel pour l'analyse de sécurité des applications mobiles.

---

## 1. Installation et preuve

### 1.1 Prérequis vérifiés

Avant toute installation, les versions de Python et pip ont été vérifiées :

```bash
python --version
pip --version
```

**Résultat obtenu :**
<img width="475" height="96" alt="Vérification version python et pip" src="https://github.com/user-attachments/assets/182f4aec-ce8b-4cf4-ac2a-9c98dba8d5ad" />

> Python 3.14.3 et pip 26.1 sont disponibles.

### 1.2 Installation de Frida

```bash
pip install --upgrade frida frida-tools
```

### 1.3 Vérification de l'installation

```bash
frida --version
frida-ps --version
python -c "import frida, sys; print('frida', frida.__version__)"
adb devices
```

**Résultat obtenu :**

<img width="479" height="196" alt="Vérification frida " src="https://github.com/user-attachments/assets/56a128c0-01f1-4d91-b594-f37f1607d013" />

> Frida 17.9.1 est correctement installé. L'émulateur `emulator-5554` est bien détecté par ADB avec le statut `device`.

---

## 2. Déploiement Android

### 2.1 Identification de l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
```

> Résultat : `x86_64` — l'émulateur Android Studio utilise une architecture x86_64.

### 2.2 Téléchargement de frida-server

Le binaire `frida-server-17.9.1-android-x86_64.xz` a été téléchargé depuis :

```
https://github.com/frida/frida/releases
```

### 2.3 Déploiement sur l'émulateur

```bash
# Décompression (Linux/macOS)
unxz frida-server-17.9.1-android-x86_64.xz

# Copie vers l'émulateur
adb push frida-server-17.9.1-android-x86_64 /data/local/tmp/

# Attribution des droits d'exécution
adb shell chmod 755 /data/local/tmp/frida-server.1-android-x86_64
```

### 2.4 Activation du mode root (émulateur)

L'émulateur utilisant une image **Google APIs** (sans Google Play), le mode root a pu être activé via :

```bash
adb root
adb shell id
```

> uid=0(root) — le mode root est actif.

### 2.5 Lancement de frida-server

```bash
adb shell
/data/local/tmp/frida-server.1-android-x86_64 &
ps -A | grep 9279
```

**Résultat obtenu :**

<img width="482" height="184" alt="Frida server tourne" src="https://github.com/user-attachments/assets/5c09933c-4245-41bb-9704-afb33f30b465" />

> Le processus `frida-server` tourne avec le PID 9279. Le message SELinux est normal sur émulateur et peut être ignoré.

### 2.6 Redirection des ports ADB

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

**Résultat obtenu :**
<img width="438" height="76" alt="Redirection ports" src="https://github.com/user-attachments/assets/ee1932df-760b-4cd6-a36a-3d32e827ba4c" />

> Les ports 27042 et 27043 sont correctement redirigés.

### 2.7 Liste des processus et applications

```bash
frida-ps -U       # Liste des processus
frida-ps -Uai     # Liste des applications avec package name
```

**Liste des processus :**
<img width="458" height="245" alt="Liste des processus" src="https://github.com/user-attachments/assets/26d5f327-b908-49c5-9a52-4b78dd4072fa" />

**Liste des applications :**
<img width="478" height="243" alt="Liste des apps" src="https://github.com/user-attachments/assets/f46d73d3-f56e-4ed4-805d-ff060a4f7b83" />

> Frida communique correctement avec l'émulateur et liste l'ensemble des processus et applications actifs.

---

## 3. Injection

### 3.1 Création du script hello.js

Le fichier `hello.js` a été créé avec la commande suivante :

```bash
echo Java.perform(function () { console.log("[+] Frida Java.perform OK"); }); > hello.js
```

**Capture de la création du fichier :**

<img width="458" height="35" alt="Création du fichier java" src="https://github.com/user-attachments/assets/0d4aa95d-84e5-4443-9c7f-4be716531262" />

**Contenu du fichier :**

```javascript
Java.perform(function () {
  console.log("[+] Frida Java.perform OK");
});
```

### 3.2 Injection dans com.android.settings

```bash
frida -U -f com.android.settings -l hello.js
```

Puis dans la console Frida :

```
%resume
```

**Résultat obtenu :**
<img width="461" height="341" alt="perform OK sur android settings" src="https://github.com/user-attachments/assets/66e08c31-7b21-42cd-a02a-6dcb91767c3f" />

> L'application `com.android.settings` démarre correctement et la console Frida affiche :
> ```
> [+] Frida Java.perform OK
> ```

Ce résultat confirme que :
- Frida est bien connecté à l'émulateur
- Le processus cible est correctement instrumenté
- L'API Java de Frida fonctionne

---

## 4. Dépannage

### 4.1 Simulation de l'erreur

L'erreur a été simulée en arrêtant `frida-server` puis en tentant une connexion :

```bash
adb forward --remove tcp:27042
adb shell pkill -f frida-server
frida -U -f com.android.settings -l hello.js
```

**Résultat obtenu :**
<img width="481" height="298" alt="Simulation d&#39;erreur" src="https://github.com/user-attachments/assets/1dfa1301-4c93-44f7-b14e-f8faa8d9b475" />


**Message d'erreur :**
```
Failed to spawn: need Gadget to attach on jailed Android; its default location is: ...frida\gadget-android-arm64.so
```

### 4.2 Diagnostic

| Étape | Commande | Interprétation |
|-------|----------|----------------|
| Vérifier si frida-server tourne | `adb shell ps -A \| findstr frida` | Aucun résultat = serveur arrêté |
| Vérifier la connexion ADB | `adb devices` | L'émulateur doit afficher `device` |
| Vérifier les ports | `adb forward --list` | Les ports 27042/27043 doivent être listés |

**Cause de l'erreur :** `frida-server` a été arrêté. Sans le serveur actif, Frida ne peut pas spawner ni s'attacher à des applications Android.

### 4.3 Correction

```bash
# 1. Réactiver le mode root
adb root

# 2. Relancer frida-server
adb shell /data/local/tmp/frida-server.1-android-x86_64 &

# 3. Vérifier qu'il tourne
adb shell ps -A | findstr frida

# 4. Rétablir la redirection des ports
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043

# 5. Tester la connexion
frida-ps -U
```

> Après ces étapes, la connexion est rétablie et `frida-ps -U` liste à nouveau les processus de l'émulateur.

---

## Conclusion

Ce lab a permis de mettre en place un environnement Frida complet et fonctionnel sur Windows avec un émulateur Android Studio. Les points clés retenus sont :

- **Frida 17.9.1** a été installé avec succès via pip et vérifié via CLI et Python.
- **frida-server** a été déployé sur un émulateur x86_64 et lancé en mode root grâce à la commande `adb root`.
- **L'injection Java** via `Java.perform()` a été validée avec succès sur `com.android.settings`.
- **Le diagnostic d'erreur** a montré que l'arrêt de `frida-server` provoque une erreur de type `need Gadget to attach on jailed Android`, facilement corrigée en relançant le serveur.

Frida constitue une base solide pour des analyses plus avancées : hook de méthodes Java sensibles, bypass de détection root/debug, ou analyse dynamique des échanges réseau.

---

> **Auteur :** DOSSAH Yao Landry  
> **Date :** 27 Avril 2026
