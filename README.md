# 📱 InMyInventory - App Android

WebView app per **www.inmyinventory.altervista.org**

---

## 🚀 Come ottenere l'APK in 5 minuti (senza installare niente)

### Passo 1 — Crea un account GitHub
Vai su **https://github.com** e registrati gratis (se non ce l'hai già).

### Passo 2 — Crea un nuovo repository
1. Clicca su **"New repository"** (pulsante verde in alto a destra)
2. Nome: `InMyInventory-Android`
3. Lascia tutto il resto come sta
4. Clicca **"Create repository"**

### Passo 3 — Carica i file del progetto
Nel repository appena creato:
1. Clicca su **"uploading an existing file"**
2. Trascina TUTTI i file e le cartelle di questo progetto
3. Clicca **"Commit changes"**

> ⚠️ Assicurati di caricare anche le cartelle nascoste: `.github/workflows/build.yml`

### Passo 4 — Aspetta la compilazione (3-5 minuti)
1. Vai sulla tab **"Actions"** del repository
2. Vedrai il workflow **"Build APK"** partito automaticamente
3. Aspetta che il cerchio diventi ✅ verde

### Passo 5 — Scarica l'APK
1. Clicca sul workflow completato
2. In fondo alla pagina trovi la sezione **"Artifacts"**
3. Clicca su **"InMyInventory-APK"** per scaricarlo
4. Estrai lo ZIP → trovi `app-debug.apk`

### Passo 6 — Installa sul telefono
1. Copia l'APK sul telefono (via cavo, WhatsApp, Drive, ecc.)
2. Aprilo dal telefono
3. Se chiede i permessi per "fonti sconosciute" → abilita e installa

---

## ✨ Funzionalità dell'app

- 🌐 **WebView completa** del sito inmyinventory.altervista.org
- 🔄 **Pull-to-refresh**: trascina verso il basso per ricaricare
- 🍪 **Cookie persistenti**: rimani loggato anche chiudendo l'app
- 📡 **Schermata offline**: messaggio chiaro quando non c'è internet
- ⬅️ **Tasto Back**: naviga indietro nella WebView, o chiedi conferma per uscire
- 🎨 **Icona personalizzata** con il logo InMyInventory

---

## 📁 Struttura del progetto

```
InMyInventory-Android/
├── .github/workflows/build.yml     → Compilazione automatica GitHub Actions
├── app/
│   ├── src/main/
│   │   ├── java/it/inmyinventory/
│   │   │   └── MainActivity.java   → Logica principale WebView
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml
│   │   │   ├── values/             → colori, stili, stringhe
│   │   │   └── mipmap-*/           → icone app
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```
