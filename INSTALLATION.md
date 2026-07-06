# 📦 Guida Installazione e Setup

Questa guida ti accompagnerà nel setup della Wedding Seating Planner su GitHub Pages in pochi minuti.

---

## 🎯 Opzione 1: Usa Online (Velocissimo - 2 minuti)

### Se hai già un repository GitHub:

1. **Scarica il file** `seating-plan.html` da questo repository
2. **Caricalo nel tuo repository** (drag & drop su GitHub)
3. **Abilita GitHub Pages**:
   - Vai su **Settings** → **Pages**
   - Branch: `main` (o `master`)
   - Folder: `/ (root)`
   - Click **Save**
4. **Accedi all'app**: `https://[tuo-username].github.io/[nome-repo]/seating-plan.html`

✅ **Fatto!** È subito online.

---

## 🎯 Opzione 2: Crea un Nuovo Repository da Zero (5 minuti)

### Passo 1: Crea il Repository su GitHub

1. Vai a [github.com/new](https://github.com/new)
2. Nome: `wedding-seating-planner` (o quello che preferisci)
3. Descrizione: "Web app per gestire posti a sedere matrimoni"
4. Scegli **Public** (per GitHub Pages)
5. Click **Create repository**

### Passo 2: Aggiungi i File

#### Opzione A - Via Web (Click & Upload)
1. Nel repository, click **Add file** → **Upload files**
2. Trascina i file:
   - `seating-plan.html`
   - `README.md`
3. Click **Commit changes**

#### Opzione B - Via Linea di Comando
```bash
# Clone il repo
git clone https://github.com/[tuo-username]/wedding-seating-planner.git
cd wedding-seating-planner

# Aggiungi i file
# (copia seating-plan.html e README.md nella cartella)

# Commit e push
git add .
git commit -m "Initial commit: Wedding Seating Planner"
git push origin main
```

### Passo 3: Abilita GitHub Pages

1. Nel repository, vai a **Settings**
2. Sezione **Pages** (sinistra)
3. Branch: seleziona `main`
4. Folder: `/` (root)
5. Click **Save**

### Passo 4: Accedi all'App

Aspetta 1-2 minuti, poi apri:
```
https://[tuo-username].github.io/wedding-seating-planner/seating-plan.html
```

✅ **Fatto! L'app è live!**

---

## 🎯 Opzione 3: Setup Locale (Sviluppo)

### Requisiti
- Git installato
- Browser moderno (Chrome, Firefox, Safari, Edge)
- Editor di testo (VS Code consigliato)

### Passo 1: Scarica i File

```bash
# Se cloni il repository
git clone https://github.com/[tuo-username]/wedding-seating-planner.git
cd wedding-seating-planner
```

**OPPURE**

Scarica manualmente i file e mettili in una cartella.

### Passo 2: Apri in Browser

Doppio-click su `seating-plan.html`

**OU** via linea di comando:
```bash
# macOS
open seating-plan.html

# Linux
xdg-open seating-plan.html

# Windows
start seating-plan.html
```

### Passo 3: Prova l'App

- ✅ Crea un tavolo
- ✅ Importa ospiti
- ✅ Trascina ospiti su sedie
- ✅ Esporta JSON
- ✅ Ricarica la pagina (i dati rimangono!)

✅ **Funziona offline! Nessun server richiesto.**

---

## 🚀 Deploy su Netlify (Alternativa a GitHub Pages)

### Passo 1: Crea Account Netlify

Vai a [netlify.com](https://netlify.com) e registrati (gratuito).

### Passo 2: Carica il File

1. Click **Add new site** → **Deploy manually**
2. Trascina `seating-plan.html` nella zona di drop
3. Aspetta 1 secondo

### Passo 3: Accedi

Netlify genera automaticamente un URL:
```
https://[random-name-123].netlify.app
```

✅ **L'app è online in 30 secondi!**

### Bonus: Auto-Deploy da GitHub

1. Connetti il tuo repository GitHub a Netlify
2. Ogni push a `main` = nuovo deploy automatico
3. URL rimane sempre lo stesso

---

## 🚀 Deploy su Vercel (Alternativa Ultra-Veloce)

### Passo 1: Crea Account

Vai a [vercel.com](https://vercel.com) (gratuito).

### Passo 2: Importa Repository

1. Click **New Project**
2. Seleziona il repository da GitHub
3. Click **Import**

### Passo 3: Deploy

Vercel deploya automaticamente:
```
https://[nome-progetto-random].vercel.app
```

✅ **Done!**

---

## 📋 Checklist Post-Deploy

Dopo aver messo online l'app, controlla:

- [ ] Pagina carica senza errori
- [ ] Puoi creare tavoli
- [ ] Puoi importare ospiti
- [ ] Drag-and-drop funziona
- [ ] Dati si salvano dopo refresh
- [ ] Puoi esportare JSON
- [ ] Mobile view funziona (resize browser)

---

## 🔧 Troubleshooting

### "Errore 404 - Pagina non trovata"

**Causa**: Percorso URL sbagliato.

**Soluzione**: Controlla che l'URL sia:
```
https://[username].github.io/[nome-repo]/seating-plan.html
                                          ↑ Non dimenticare questo!
```

### "GitHub Pages non è attivo"

**Causa**: Non hai abilitato Pages.

**Soluzione**:
1. Repository Settings → Pages
2. Source: seleziona il branch (main/master)
3. Salva

### "LocalStorage non funziona"

**Causa**: Browser ha storage disabilitato.

**Soluzione**:
1. Apri DevTools (F12)
2. Console → Controlla per errori
3. Prova un altro browser
4. Controlla impostazioni privacy browser

### "Drag-and-drop non funziona"

**Causa**: Bug del browser / cache.

**Soluzione**:
1. Ricarica pagina (Ctrl+F5 o Cmd+Shift+R)
2. Svuota cache browser
3. Prova su browser diverso

---

## 📱 Testa su Mobile

Importante: L'app deve funzionare su smartphone!

### Testa Localmente
1. Apri l'HTML locale nel browser
2. Premi F12 (DevTools)
3. Click sull'icona mobile (tablet icon) in alto a sinistra
4. Scegli "iPhone X" o "Pixel 5"
5. Prova drag-drop e tap

### Testa Online
1. Apri l'URL da smartphone
2. Prova tutte le funzionalità
3. Verifica orientamento landscape/portrait

---

## 🔐 Configurazioni Avanzate (Opzionale)

### Custom Domain (GitHub Pages)

1. Compra un dominio (namecheap.com, Google Domains, etc.)
2. Repository Settings → Pages → Custom domain
3. Aggiungi il tuo dominio
4. Configura DNS nel provider

### HTTPS (Automatico!)

GitHub Pages abilita HTTPS gratis per tutti i siti. Niente da fare!

### Analytics (Opzionale)

Se vuoi tracciare visite:
1. Crea account Google Analytics
2. Aggiungi GA tracking code nel `<head>` del file HTML
3. Scopri quante persone usano l'app!

---

## 🎓 Prossimi Passi

### Per Utenti Semplici
- ✅ Usa l'app online
- ✅ Esporta JSON per backup
- ✅ Condividi URL con altri

### Per Sviluppatori
- 🔧 Modifica i colori nel CSS
- 🔧 Aggiungi nuove feature
- 🔧 Customizza i font
- 🔧 Pubblica su NPM (se vorrai)

---

## 📚 Risorse Utili

- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [Netlify Docs](https://docs.netlify.com)
- [Vercel Docs](https://vercel.com/docs)
- [Tailwind CSS](https://tailwindcss.com)
- [MDN - LocalStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

---

## ✅ Completato!

Congratulazioni! La tua Wedding Seating Planner è ora online.

**Condividi il link con gli sposi e divertiti! 🎉**

---

_Domande? Apri un issue su GitHub o scrivi un'email._
