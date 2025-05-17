# 📘 docdocphp

`docdocphp` è un sistema avanzato per la **generazione di documentazione PHP**, che integra:

- 📄 Parsing automatico del codice con [phpDocumentor](https://www.phpdoc.org/)
- ✍️ Documentazione parallela in Markdown strutturato
- 🔗 Navigazione e stile coerente tra documentazione PHP, Markdown e Wiki GitHub

---

## 📦 Obiettivi del progetto

- Fornire una **documentazione chiara e completa** del codice PHP
- Aggiungere documentazione contestuale tramite file `.md` esterni
- Integrare facilmente sezioni personalizzate, esempi e approfondimenti

---

## 🧱 Struttura del progetto

```text
docdocphp/
│
├── src/                    # Codice sorgente PHP
├── docs/                   # Documentazione Markdown estesa
├── templates/              # Template Twig personalizzati per phpdoc
├── phpdoc/                 # Wrapper PHP personalizzato di phpDocumentor
│   └── run.php             # Punto di ingresso alternativo (senza CLI)
└── README.md               # Questo file
```

---

## 🛠️ Requisiti

- PHP 8.1+
- Composer
- phpDocumentor (incluso nel progetto come sottodirectory o dependency)
- VSCode (consigliato per la gestione integrata)

---

## 🚀 Esecuzione

```bash
php phpdoc/run.php
```

Oppure, per rigenerare anche la documentazione MD:

```bash
php phpdoc/run.php --with-md
```

---

## 📁 Documentazione extra

Vedi la sezione [Wiki](https://github.com/GioCo69/docdocphp/wiki) per guide, esempi e flussi di lavoro avanzati.

---

## 📌 TODO

- [ ] Integrazione live della Wiki con l'albero di documentazione
- [ ] Configurazione personalizzata per menu e ToC
- [ ] Compatibilità con GitHub Pages

---

## 📜 Licenza

Questo progetto è distribuito sotto licenza MIT.
