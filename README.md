# 🐍 LAB 19 — Snake
### PwnSec CTF 2024 · Catégorie : Mobile · Difficulté : Hard

---

## 📋 Description du challenge

Un APK Android nommé `snake.apk` est fourni. L'application embarque une protection anti-root qui empêche son exécution sur les environnements d'analyse (émulateurs rootés, appareils rootés). Une fois cette protection contournée, une vulnérabilité de **désérialisation SnakeYAML** permet de déclencher l'exécution de code arbitraire et d'extraire le flag.

> **Thème référence :** Le nom "Snake", la classe `BigBoss`, le flag `We're not tools of the government, or anyone else` — tout renvoie à *Metal Gear Solid* et à son héros **Solid Snake**. Le jeu de mots sur *SnakeYAML* (la lib Java de parsing YAML) est au cœur du challenge.

---

## 🎯 Objectif

Extraire le flag de la forme :

```
PWNSEC{...}
```

---

## 🛠️ Outils requis

| Outil | Usage |
|---|---|
| `adb` | Communication avec l'émulateur/device Android |
| `jadx` | Décompilation Java (lecture du code source) |
| `apktool` | Décompilation/recompilation smali |
| `apksigner` | Signature du nouvel APK |
| `Java JDK` (>= 21) | Requis par apksigner |
| Éditeur de texte | Modification des fichiers `.smali` |
| PowerShell | Création du payload YAML |

---

## 🔍 Étape 1 — Installation initiale & première observation

On installe l'APK original sur un émulateur rooté (ou un device rooté) via ADB :

```powershell
adb install snake.apk
```
<img width="768" height="138" alt="image" src="https://github.com/user-attachments/assets/7a8710bc-2c11-4a40-a3de-46c13f644daa" />

```
Performing Streamed Install
Success
```

✅ L'APK s'installe correctement. Mais au lancement, l'application se ferme immédiatement sur un environnement rooté.

---

## 🔎 Étape 2 — Analyse statique avec JADX

On décompile le code avec **jadx** pour lire le Java reconstitué.

### `onCreate()` — Point d'entrée de l'application
<img width="699" height="169" alt="image" src="https://github.com/user-attachments/assets/738f5012-877c-45ed-bdef-e8de9223efc7" />

```java
@Override
public final void onCreate(Bundle bundle) {
    super.onCreate(bundle);
    setContentView(R.layout.activity_main);
    if (isDeviceRooted(getApplicationContext())) {
        Log.w("Rooted", "Root detected! Exiting application.");
        finish();
        System.exit(0);
    }
    // ...
}
```

**Constat :** Dès le démarrage, l'app appelle `isDeviceRooted()`. Si le device est rooté → `finish()` + `System.exit(0)`. C'est notre première protection à contourner.

### Gestion des permissions

```java
int i2 = Build.VERSION.SDK_INT;
if (((i2 >= 33) || !TextUtils.equals("android.permission.POST_NOTIFICATIONS",
    "android.permission.READ_EXTERNAL_STORAGE"))
    ? checkPermission("android.permission.READ_EXTERNAL_STORAGE") : C();
    return;

String[] strArr = {"android.permission.READ_EXTERNAL_STORAGE"};
```

L'app demande également l'accès au stockage externe — indice sur la façon dont elle lit les données (potentiellement un fichier YAML externe).

---
<img width="1360" height="258" alt="image" src="https://github.com/user-attachments/assets/731807d3-6b43-483a-a934-d6bc8b141f16" />


## ⚙️ Étape 3 — Décompilation smali avec Apktool

Pour patcher le binaire, on a besoin du **code smali** (bytecode Dalvik lisible) :

```powershell
apktool d snake.apk -o snake_smali
```
<img width="1162" height="436" alt="image" src="https://github.com/user-attachments/assets/c4628d4d-4201-4de4-8ab0-6208439d9d58" />


```
I: Using Apktool 3.0.2 on snake.apk with 4 threads
I: Loading resource table...
I: Baksmaling classes.dex...
I: Decoding value resources...
I: Loading resource table from file: C:\...\apktool\framework\1.apk
I: Decoding file resources...
I: Generating values XMLs...
I: Decoding AndroidManifest.xml with resources...
I: Copying original files...
I: Copying assets...
I: Copying lib...
I: Copying unknown files...
```

On navigue ensuite dans le dossier smali :

```powershell
cd snake_smali/smali/com/pwnsec/snake/
```

---

## 🔧 Étape 4 — Patch du smali (bypass du root check)

On ouvre `MainActivity.smali` et on localise la méthode `isDeviceRooted` :

### Avant le patch (logique réelle de détection)
```smali
.method public static isDeviceRooted(Landroid/content/Context;)Z
    .locals 1

    # ... vérifications su, build tags, chemins système, etc.

    const/4 v0, 0x1    ← retourne true si rooté
    return v0
.end method
```

### Après le patch ✅
```smali
.method public static isDeviceRooted(Landroid/content/Context;)Z
    .locals 1

    const/4 p0, 0x0    ← force le retour à false (jamais rooté)

    return p0
.end method
```
<img width="907" height="699" alt="image" src="https://github.com/user-attachments/assets/5c1fef58-c9f1-4bab-9afb-01e473256c42" />

**Explication :** On remplace tout le corps de la méthode par un simple `const/4 p0, 0x0` (= `false`) suivi d'un `return p0`. L'application ne détectera plus jamais un environnement rooté.

---

## 📦 Étape 5 — Reconstruction de l'APK patché

```powershell
apktool b snake_smali -o snake_patched.apk
```

```
I: Using Apktool 3.0.2 on snake.apk with 4 threads
I: Smaling smali folder into classes.dex...
I: Building resources with aapt2...
I: Building apk file...
I: Importing assets...
I: Importing lib...
I: Importing unknown files...
I: Built apk into: snake_patched.apk
```

✅ L'APK patché est généré (`snake_patched.apk`).
<img width="1105" height="295" alt="image" src="https://github.com/user-attachments/assets/7a068b6b-2ec3-4358-9853-49400ff0f0d2" />

---

## ✍️ Étape 6 — Signature de l'APK

Un APK non signé ne peut pas être installé. On utilise le **debug keystore** standard avec `apksigner`.

```powershell
# Configurer JAVA_HOME
$env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-21.0.8.9-hotspot"

# Signer l'APK
& "C:\...\Android\Sdk\build-tools\36.1.0\apksigner.bat" sign `
    --ks debug.keystore `
    --ks-pass pass:android `
    --key-pass pass:android `
    --out snake_signed.apk `
    snake_patched.apk
```

Vérification du fichier produit :

```powershell
ls snake_signed.apk
```

```
Mode       LastWriteTime   Length  Name
----       -------------   ------  ----
-a----     06/06/2026      14:58   5920949  snake_signed.apk
```
<img width="1600" height="438" alt="image" src="https://github.com/user-attachments/assets/c29e9b8d-c920-4bd6-a82c-49d74a0ee5ec" />


### Vérification de la signature

```powershell
& "C:\...\apksigner.bat" verify snake_signed.apk
echo $?
```

```
True
```
<img width="1600" height="159" alt="image" src="https://github.com/user-attachments/assets/47fcb481-0a47-4ffa-be69-bebfd0839a92" />

✅ La signature est valide.

---

## 📲 Étape 7 — Installation de l'APK patché

```powershell
adb install snake_signed.apk
```

```
Performing Streamed Install
Success
```

L'application se lance maintenant sans se fermer, même sur un émulateur rooté. Le bypass anti-root est opérationnel.
<img width="894" height="124" alt="image" src="https://github.com/user-attachments/assets/de0fb779-507f-43f5-a5dd-6ac6454e82dc" />

---

## 💣 Étape 8 — Exploitation SnakeYAML (désérialisation)

L'analyse du code révèle que l'application utilise la librairie **SnakeYAML** pour parser un fichier YAML lu depuis le stockage externe. Cette librairie est vulnérable à une **désérialisation arbitraire** via la directive `!!` (type tag explicite).

### Classe cible identifiée
```
com.pwnsec.snake.BigBoss
```

### Création du payload YAML malveillant

En PowerShell, on crée le fichier `Skull_Face.yml` :

```powershell
$payload = '!!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaake"]'

[System.IO.File]::WriteAllText(
    "$env:USERPROFILE\Desktop\snake\snake\Skull_Face.yml",
    $payload,
    (New-Object System.Text.UTF8Encoding $false)   # UTF-8 sans BOM
)
```

Vérification du contenu :

```powershell
Get-Content "$env:USERPROFILE\Desktop\snake\snake\Skull_Face.yml"
```

```
!!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaake"]
```
<img width="1387" height="304" alt="image" src="https://github.com/user-attachments/assets/94ef4e25-5f83-4071-9ce7-be69937d23e7" />

### Comment ça fonctionne ?

| Élément | Rôle |
|---|---|
| `!!com.pwnsec.snake.BigBoss` | Force SnakeYAML à instancier cette classe Java |
| `["Snaaaaaaaaaaaaake"]` | Argument passé au constructeur |
| Résultat | La classe `BigBoss` est instanciée, son constructeur s'exécute et imprime/retourne le flag |

> **Mécanisme :** SnakeYAML, lorsqu'il rencontre le tag `!!`, tente d'instancier la classe Java spécifiée via réflexion. Si la classe `BigBoss` est présente dans le classpath de l'app et que son constructeur réalise une action (comme afficher le flag), on peut déclencher cette exécution sans jamais avoir accès au code source complet.

### Déploiement du payload

On pousse le fichier YAML sur le device/émulateur via ADB :

```powershell
adb push Skull_Face.yml /sdcard/Skull_Face.yml
```

Puis on déclenche la lecture du fichier dans l'application (via l'interface ou automatiquement au démarrage).

---

## 🏁 Étape 9 — Récupération du flag

Après exécution du payload, le flag s'affiche :

```
PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```
<img width="339" height="14" alt="image" src="https://github.com/user-attachments/assets/38db3795-c23b-4443-82b5-18b6e5ff6e04" />

---

## 🧠 Récapitulatif de la chaîne d'exploitation

```
[1] Installation APK original
         ↓
[2] Analyse statique JADX → détection du root check
         ↓
[3] Décompilation smali (apktool)
         ↓
[4] Patch isDeviceRooted() → toujours false
         ↓
[5] Recompilation + Signature APK patché
         ↓
[6] Installation APK patché → app fonctionnelle
         ↓
[7] Identification de la vuln SnakeYAML (désérialisation)
         ↓
[8] Craft payload YAML → !!com.pwnsec.snake.BigBoss
         ↓
[9] Déclenchement → FLAG 🎉
```

---

## 📚 Concepts clés abordés

- **Android Reverse Engineering** : Décompilation smali avec apktool, lecture Java avec jadx
- **Anti-root bypass** : Patch de bytecode Dalvik (.smali) pour neutraliser une détection d'environnement
- **APK re-signing** : Reconstruction et re-signature d'un APK modifié
- **SnakeYAML Deserialization** : Exploitation du type tag `!!` pour instancier des classes arbitraires
- **ADB** : Déploiement et communication avec un appareil Android

---

## 🔗 Références

- [SnakeYAML Deserialization - HackTricks](https://book.hacktricks.xyz/pentesting-web/deserialization#snakeyaml)
- [Apktool Documentation](https://apktool.org/)
- [apksigner — Android Developer Docs](https://developer.android.com/tools/apksigner)
- [Smali/Baksmali Reference](https://github.com/JesusFreke/smali)

