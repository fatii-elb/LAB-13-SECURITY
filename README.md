# LAB 13 — Bypass de la Détection de Root Android avec Objection

**Cours :** Sécurité des applications mobiles
**Outil principal :** Objection v1.12.4 (basé sur Frida)
**Application cible :** RootBeer Sample (`com.scottyab.rootbeer.sample`)
**Environnement :** Émulateur Android 5554 (Android 14, x86_64)

---

## Objectif

Réaliser un bypass de la détection de root sur une application Android en utilisant Objection, puis valider que l'application ne détecte plus le root après l'injection.

---

## Environnement utilisé

| Élément | Détail |
|---|---|
| OS | Windows 10 |
| Python | 3.14.4 |
| pip | 26.0.1 |
| Frida | 17.9.6 |
| Objection | 1.12.4 |
| ADB | 1.0.41 |
| Appareil | Émulateur Android 5554 (Android 14, x86_64) |
| App cible | com.scottyab.rootbeer.sample (RootBeer Sample 0.6) |

---

## Exercice 1 — Preuve d'installation et de connexion (20 pts)

Vérification que tous les outils sont correctement installés :

```
python --version
pip --version
adb devices
frida --version
```

Résultats obtenus :

```
Python 3.14.4
pip 26.0.1
emulator-5554   device
17.9.6
```

<img width="1666" height="563" alt="image" src="https://github.com/user-attachments/assets/af98cbc7-6d90-4cab-9e35-ba3da569d2c4" />

<img width="1682" height="539" alt="image" src="https://github.com/user-attachments/assets/8cc7126d-054d-4cfe-b9f2-1382a2646e87" />

Installation d'Objection :

```
pip install --upgrade objection
```

Résultat :

```
Successfully installed objection-1.12.4
```

Vérification qu'Objection fonctionne :

```
objection --help
```

<img width="1656" height="834" alt="image" src="https://github.com/user-attachments/assets/7846d613-e8b2-4586-93b7-e30c8570a445" />
<img width="966" height="874" alt="image" src="https://github.com/user-attachments/assets/f539da90-f620-4338-9c96-a0bd95823021" />

---

## Exercice 2 — Démarrage et visibilité (20 pts)

### Démarrage de frida-server sur l'émulateur

```
adb shell "/data/local/tmp/frida-server -l 0.0.0.0 &"
```

Vérification que frida-server tourne :

```
adb shell ps | findstr frida
```

Résultat :

```
root  6315  1  12608304  178940  do_sys_poll  0  S  frida-server
```

<img width="979" height="158" alt="image" src="https://github.com/user-attachments/assets/ec6ba0be-444e-4000-9179-8c3e326f3224" />

### Installation de l'application cible

```
adb install C:\Users\LENOVO\Downloads\RootBeer_Sample-0.6.apk
```
<img width="973" height="112" alt="image" src="https://github.com/user-attachments/assets/855af797-78a7-4195-b3f9-9cf1ea2cc2af" />
<img width="430" height="916" alt="image" src="https://github.com/user-attachments/assets/710362df-500e-4c2f-818a-06483fd96806" />


### Lancement d'Objection en mode explore

L'application RootBeer Sample est ouverte sur l'émulateur, puis Objection est attaché :

```
objection -g com.scottyab.rootbeer.sample explore
```

Résultat — invite de session Objection :

```
com.scottyab.rootbeer.sample (run) on (Android: 14) [usb] #
```

<img width="975" height="428" alt="image" src="https://github.com/user-attachments/assets/841f6144-81cd-42fa-b80a-410cb42bddb9" />

---

## Exercice 3 — Bypass Java avec Objection (40 pts)

### Avant le bypass

L'application RootBeer Sample est lancée sans instrumentation. En appuyant sur le bouton de vérification, l'application effectue tous ses checks de détection de root.


### Exécution du bypass

Dans la console Objection, la commande suivante est exécutée :

```
android root disable
```

Résultat dans la console :

```
(agent) Registering job 721512. Name: root-detection-disable
```

<img width="959" height="368" alt="image" src="https://github.com/user-attachments/assets/a37503cc-2731-46b6-b5e2-b184ccac188d" />

### Après le bypass

Après l'injection, l'application RootBeer Sample est relancée. En appuyant sur le bouton de vérification, tous les checks passent au vert.

<img width="442" height="842" alt="image" src="https://github.com/user-attachments/assets/7a119bb1-76c3-4a62-a083-6ed11828eb05" />

### Ce que fait android root disable

Objection installe des hooks Java via Frida qui interceptent les checks de root et renvoient de fausses réponses :

| Check intercepté | Réponse falsifiée |
|---|---|
| `Build.TAGS` | Retourne `release-keys` |
| `File.exists()` | Retourne `false` pour `/system/xbin/su`, `busybox`, etc. |
| `Runtime.exec()` | Bloque l'exécution de `su` |
| `RootBeer.isRooted()` | Retourne `false` |

---

## Exercice 4 — Bonus : Checks natifs (20 pts)

Pour identifier les appels natifs utilisés par l'application, on utilise `frida-trace` :

```
frida-trace -U -i open -i access -i stat -i openat com.scottyab.rootbeer.sample
```

Cette commande trace les appels système natifs (`open`, `access`, `stat`, `openat`) en temps réel, révélant quels chemins suspects sont vérifiés au niveau C/C++.



Pour neutraliser un check natif spécifique, on peut forcer la valeur de retour d'une méthode Java passerelle depuis la console Objection :

```
android hooking search classes root
android hooking set return_value com.scottyab.rootbeer.RootBeer isRooted false
```



---

## Résumé des livrables

| # | Exercice | Points | Statut |
|---|---|---|---|
| 1 | Preuve d'installation (objection, frida, adb) | 20 pts | ✅ |
| 2 | frida-server actif + session Objection ouverte | 20 pts | ✅ |
| 3 | Bypass Java avec android root disable — avant/après | 40 pts | ✅ |
| 4 | Bonus : identification appel natif avec frida-trace | 20 pts | ✅ |
| **Total** | | **100 pts** | ✅ |

---

## Note éthique

Toutes les techniques utilisées dans ce lab ont été appliquées uniquement sur des applications et un environnement de test dédiés à la formation en sécurité mobile (RootBeer Sample, OWASP MSTG). Aucune application réelle n'a été ciblée.

---

## Références

- Objection : https://github.com/sensepost/objection
- Frida : https://frida.re/
- RootBeer : https://github.com/scottyab/rootbeer
- ADB Platform Tools : https://developer.android.com/tools/releases/platform-tools
