<!-- Logo: add assets/logo.svg here -->

<h1 align="center">ReadmeSkill</h1>

<h3 align="center">README chiari, scritti a partire dal codice.</h3>
<p align="center">Skill per Claude Code. Un solo file Markdown, senza script né dipendenze. Open source.</p>

<p align="center">
  <a href="#installazione"><b>Installazione</b></a> · <a href="#uso">Uso</a> ·
  <a href="#come-funziona">Come funziona</a> · <a href="#limiti">Limiti</a> ·
  <a href="#documentazione">Documentazione</a> · <a href="#licenza">Licenza</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="Licenza MIT"></a>
  <a href="skills/writing-readmes/SKILL.md"><img src="https://img.shields.io/badge/Claude_Code-skill-D97757" alt="Skill per Claude Code"></a>
  <a href="skills/writing-readmes/SKILL.md"><img src="https://img.shields.io/badge/format-Markdown-lightgrey" alt="Formato Markdown"></a>
</p>

<p align="center"><sub><b>Italiano</b> · <a href="README.en.md">English</a></sub></p>

ReadmeSkill insegna a Claude Code a scrivere, aggiornare e accorciare i README. Prima legge il codice, i test e la
documentazione del progetto, poi ti chiede logo, immagini, badge e sezioni. Ottieni una pagina in italiano e
una in inglese con la stessa struttura, in cui ogni comando e ogni numero viene dal progetto o da te.

## Installazione

Servono Claude Code e `git`.

### Per tutti i progetti

```sh
git clone https://github.com/GiulioCornelli/ReadmeSkill.git
mkdir -p ~/.claude/skills
cp -r ReadmeSkill/skills/writing-readmes ~/.claude/skills/
```

### Per un solo progetto

Dalla cartella del progetto, dopo aver clonato ReadmeSkill accanto:

```sh
mkdir -p .claude/skills
cp -r ../ReadmeSkill/skills/writing-readmes .claude/skills/
```

Non sai quale scegliere? Installala per tutti i progetti se la userai spesso, per uno solo se vuoi tenerla dentro quella
repository.

Per aggiornarla, esegui `git pull` nel clone e copia di nuovo la cartella.

Poi apri Claude Code nel progetto che ha bisogno di un README e scrivi:

```text
/writing-readmes
```

La skill legge il progetto e ti fa alcune domande prima di toccare qualsiasi file.

## Uso

Puoi chiamarla per nome o descrivere quello che ti serve:

| Per | Scrivi |
|---|---|
| Creare o riscrivere | `Scrivi il README di questa repository.` |
| Avere solo un parere | `Controlla README.md e dimmi cosa sembra scritto da un'AI, senza modificarlo.` |
| Aggiornare | `Aggiorna il README con le ultime modifiche.` |
| Accorciare | `Accorcia README.md e sposta i dettagli in docs/.` |

Ecco cosa cambia nel testo. LogSift è un progetto inventato per l'esempio.

**Prima**

```markdown
# 🚀 LogSift

Benvenuto in LogSift! Una soluzione potente, innovativa e completa per tutti i tuoi log.

## ✨ Funzionalità
- ⚡ **Velocissimo**: prestazioni fulminee
- 🔧 **Facile da usare**: interfaccia semplice e intuitiva
```

**Dopo**

```markdown
<h1 align="center">logsift</h1>

<h3 align="center">Trova la riga di log che ti serve.</h3>
<p align="center">Filtra file JSON dal terminale, su Linux e macOS. Open source.</p>
```

## Come funziona

Prima di scrivere, la skill ti chiede:

- **Logo**: quale mettere sopra il titolo, o se lo aggiungerai in futuro.
- **Immagini**: se vuoi aggiungerne di nuove e, quando nella pagina ce ne sono già, se vuoi spostarle o ridimensionarle.
- **Badge**: quali vuoi, quattro al massimo.
- **Sezioni extra**: ti mostra quelle di base e ti chiede se aggiungerne altre. Puoi scriverle tu o farti consigliare in base al progetto.
- **Sezioni facoltative**: supporto, roadmap, contribuire.

Se restano dubbi che cambiano la pagina, ti chiede anche quelli. Poi ti mostra la scaletta e, dopo il tuo ok, scrive `README.md` in italiano e `README.en.md`
in inglese, sempre in questo ordine:

| Parte | Contenuto |
|---|---|
| Intestazione | Logo, titolo, frase principale, menu, badge e lingue, tutto centrato |
| Descrizione | Un paragrafo di 40-70 parole |
| Installazione | La strada più semplice per prima, se il progetto si installa |
| Sezioni centrali | Da una a tre, in base al tipo di progetto: comandi e output per una CLI, codice per una libreria, funzioni e compatibilità per un'app |
| Sezioni extra | Quelle che hai scelto tra i consigli o scritto tu |
| Documentazione | Link alle guide, che restano in `docs/` |
| Sezioni facoltative | Solo quelle che hai scelto |
| Licenza | Sempre in fondo |

Se il README ha già questo formato, la skill ti fa le stesse domande, poi ti elenca le modifiche e, dopo il tuo ok, cambia
solo quelle parti in entrambe le lingue.

Alla fine riporta cosa ha cambiato, cosa ha deciso da sola, cosa non ha potuto verificare e cosa manca al progetto.

## Limiti

- Le lingue sono solo italiano e inglese, con l'italiano come pagina principale.
- Non crea loghi, screenshot o diagrammi: usa i file che esistono già.
- Non è stata ancora misurata su progetti reali, confrontando i README scritti con e senza la skill.

## Documentazione

[Regole complete della skill](skills/writing-readmes/SKILL.md) ·
[Segnala un problema](https://github.com/GiulioCornelli/ReadmeSkill/issues)

## Licenza

[MIT](LICENSE), Copyright 2026 GiulioCornelli.
