# lab15— SSL Pinning Bypass avec Frida + Burp Suite

## Objectif du TP

L’objectif de ce laboratoire est de :

* Installer et configurer Frida sur le PC et Android.
* Configurer Burp Suite comme proxy HTTPS.
* Installer le certificat CA Burp sur Android.
* Bypasser le SSL Pinning avec Frida.
* Intercepter et analyser le trafic HTTPS d’une application Android.
* Analyser les mécanismes TLS natifs (BoringSSL/OpenSSL).

---

# Environnement utilisé

| Élément          | Version              |
| ---------------- | -------------------- |
| OS PC            | Windows 10           |
| Python           | 3.14.0               |
| pip              | 25.3                 |
| ADB              | 1.0.41               |
| Frida            | 16.1.4               |
| Android Emulator | Android 11           |
| Proxy            | Burp Suite Community |

---

# Étape 1 — Installation de Frida et frida-server

## Vérification Python / pip / adb

Commandes exécutées :

```powershell
python --version
pip --version
adb version
```
<img width="737" height="209" alt="image" src="https://github.com/user-attachments/assets/c9ac7eaf-a238-4600-915f-a6c7b88116a7" />
## Vérification Frida

```powershell
frida --version
python -c "import frida; print(frida.__version__)"
```
<img width="571" height="62" alt="image" src="https://github.com/user-attachments/assets/a49e53f2-04bb-4528-907f-bd32d8935b80" />

## Vérification appareil Android

```powershell
adb devices
```

## Vérification architecture CPU

```powershell
adb shell getprop ro.product.cpu.abi
```

Résultat :

```text
x86_64
```
<img width="483" height="75" alt="image" src="https://github.com/user-attachments/assets/2b5e4861-2a49-457e-9216-3babe85e06e8" />

## Déploiement de frida-server

```powershell
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```
<img width="466" height="119" alt="image" src="https://github.com/user-attachments/assets/47e75a40-43de-4469-ba01-443d4a1b65c6" />

## Vérification Frida Android

```powershell
frida-ps -Uai
```
<img width="472" height="418" alt="image" src="https://github.com/user-attachments/assets/5bde5c24-b830-49aa-8f6d-1151b063c339" />

---

# Étape 2 — Configuration du proxy Burp Suite

## Lancement de Burp Suite

Configuration du listener proxy :

* Adresse : All interfaces
* Port : 8080
<img width="959" height="200" alt="image" src="https://github.com/user-attachments/assets/72980eec-72fa-446b-bb74-f2cd82fa68db" />

## Configuration proxy Android

Dans les paramètres Wi-Fi Android :

* Proxy : Manual
* Host : 10.0.2.2
* Port : 8080
<img width="365" height="389" alt="image" src="https://github.com/user-attachments/assets/ed62366b-8235-4c0d-9bf5-0f52878f3b54" />

## Installation du certificat CA Burp

Depuis le navigateur Android :

```text
http://burp
```

Téléchargement puis installation du certificat CA utilisateur.
<img width="357" height="260" alt="image" src="https://github.com/user-attachments/assets/ae3f4df4-8e20-4e6d-899d-9358005bb1f8" />


## Validation du proxy

Navigation vers des sites HTTPS :

* [https://example.com](https://example.com)
* [https://google.com](https://google.com)

Validation dans :

```text
Burp → Proxy → HTTP history
```

Les requêtes HTTPS apparaissent correctement.
<img width="911" height="226" alt="image" src="https://github.com/user-attachments/assets/0f36414e-b18c-4264-ba87-26b0ee2aec1a" />

---

# Étape 3 — Injection Frida dans l’application cible

## Liste des applications

```powershell
frida-ps -Uai
```

Applications utilisées :

* com.android.chrome
* owasp.mstg.uncrackable1

## Lancement avec Frida


frida -U -f com.google.android.gm -l sslpin_bypass_universal.js
<img width="738" height="404" alt="image" src="https://github.com/user-attachments/assets/3a72076a-456c-42b3-9344-767a3daa1c6a" />
<img width="545" height="287" alt="image" src="https://github.com/user-attachments/assets/3834afd9-f06e-453d-b462-8daef11359ea" />


frida -U -f owasp.mstg.uncrackable1 -l sslpin_bypass_universal.js


<img width="449" height="299" alt="image" src="https://github.com/user-attachments/assets/9eedad65-db57-47d8-afae-ead9c3c3dc0d" />
<img width="731" height="368" alt="image" src="https://github.com/user-attachments/assets/2cb61503-644a-44bb-a3ed-20686ee41640" />

<img width="873" height="248" alt="image" src="https://github.com/user-attachments/assets/20225991-b2fc-42d3-8132-0da68a898abc" />


# Étape 4 — Script universel de bypass SSL Pinning

## Script utilisé

Fichier :

```text
sslpin_bypass_universal.js
```

Le script contient :

* Hook SSLContext.init
* Hook X509TrustManager
* Hook TrustManagerImpl
* Hook OkHttp CertificatePinner
* Hook WebView SSL

## Validation

Logs Frida observés :

```text
[+] SSL bypass: SSLContext.init patched
[+] SSL bypass: X509TrustManager patches attempted
[+] SSL bypass: com.android.org.conscrypt.TrustManagerImpl patched
[+] Universal SSL pinning bypass installed
```

---

# Étape 5 — Variantes spécifiques

## OkHttp

Hook utilisé :

```javascript
okhttp3.CertificatePinner.check()
```

## Conscrypt

Hook utilisé :

```javascript
TrustManagerImpl.verifyChain()
```

## WebView

Hook utilisé :

```javascript
onReceivedSslError()
```

---

# Étape 6 — Analyse du pinning natif (BoringSSL/OpenSSL)

## Traçage des symboles TLS natifs

Commande exécutée :

```powershell
frida-trace -U -f com.android.chrome -i "SSL_*" -i "X509_*"
```

<img width="810" height="341" alt="image" src="https://github.com/user-attachments/assets/57f78d17-c281-4f34-a62f-a2057fb149b5" />

Détection des symboles :

```text
SSL_get_verify_result
SSL_CTX_set_custom_verify
SSL_read
SSL_write
SSL_connect
```

Cela confirme la présence d’une stack TLS native.

---

# Hook natif utilisé

Fichier :

```text
sslpin_bypass_native.js
```

Contenu principal :

```javascript
hook('SSL_get_verify_result', 'libssl.so');
```

Le hook remplace :

```javascript
rv.replace(ptr(0));
```

pour forcer :

```text
X509_V_OK
```

---

# Étape 7 — Validation finale

## Validation HTTPS dans Burp

Les requêtes HTTPS apparaissent avec :

* URL
* Headers
* Réponses
* TLS actif

Exemples :

```text
https://www.google.com
https://accounts.google.com
https://www.gstatic.com
```
<img width="820" height="370" alt="image" src="https://github.com/user-attachments/assets/7a752080-7c80-4183-a71c-4a2061b4ee3e" />

Avec :

```text
TLS ✓
Status 200
```

## Validation Frida

Logs observés :

```text
[+] SSL bypass:
```

pendant les connexions HTTPS.

---

# Livrables

## Captures réalisées

* frida --version
* frida-ps -Uai
* Configuration Burp
* HTTP history HTTPS
* Logs Frida
* frida-trace SSL_*

## Scripts fournis

* sslpin_bypass_universal.js
* sslpin_bypass_native.js

---

# Conclusion

Le SSL Pinning a été contourné avec succès grâce à Frida en utilisant des hooks Java et natifs.

Le trafic HTTPS des applications Android a été intercepté et déchiffré dans Burp Suite.

Les mécanismes suivants ont été analysés et neutralisés :

* SSLContext
* TrustManager
* Conscrypt
* OkHttp
* WebView
* BoringSSL/OpenSSL

Le laboratoire démontre une interception TLS complète sur Android avec instrumentation dynamique via Frida.
