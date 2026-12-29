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
  <a href="https://github.com/GiulioCornelli/ReadmeSkill/commits/main"><img src="https://img.shields.io/github/last-commit/GiulioCornelli/ReadmeSkill" alt="Data dell'ultimo commit"></a>
</p>

<p align="center"><sub><b>Italiano</b> · <a href="README.en.md">English</a></sub></p>

ReadmeSkill insegna a Claude Code a scrivere, riscrivere e accorciare i README. Prima legge il codice, i test e la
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
- **Immagini**: quali inserire tra quelle del progetto o quelle che fornisci tu.
- **Badge**: quali vuoi, quattro al massimo.
- **Sezioni specifiche**: ne consiglia alcune in base al progetto, e puoi aggiungere le tue.
- **Sezioni facoltative**: supporto, ringraziamenti, roadmap, contribuire.

Se restano dubbi che cambiano la pagina, ti chiede anche quelli. Poi scrive `README.md` in italiano e `README.en.md`
in inglese, sempre in questo ordine:

| Parte | Contenuto |
|---|---|
| Intestazione | Logo, titolo, frase principale, menu, badge e lingue, tutto centrato |
| Descrizione | Un paragrafo di 40-70 parole |
| Installazione | La strada più semplice per prima, se il progetto si installa |
| Sezioni centrali | Da una a tre, in base al tipo di progetto: comandi e output per una CLI, codice per una libreria, funzioni e compatibilità per un'app |
| Sezioni specifiche | Quelle che hai scelto tra i consigli o scritto tu |
| Documentazione | Link alle guide, che restano in `docs/` |
| Sezioni facoltative | Solo quelle che hai scelto |
| Licenza | Sempre in fondo |

Alla fine riporta cosa ha cambiato, cosa ha deciso da sola, cosa non ha potuto verificare e cosa manca al progetto.

## Limiti

- Le lingue sono solo italiano e inglese, con l'italiano come pagina principale.
- Non crea loghi, screenshot o diagrammi: usa i file che esistono già.
- Non è stata ancora misurata su progetti reali, confrontando i README scritti con e senza la skill.

## Documentazione

[Regole complete della skill](skills/writing-readmes/SKILL.md) ·
[Segnala un problema](https://github.com/GiulioCornelli/ReadmeSkill/issues)

## Ringraziamenti

L'ordine della pagina e l'intestazione vengono dal README di [colibrì](https://github.com/JustVugg/colibri). Le regole
nascono dal confronto tra i README di repository molto usate, come [ripgrep](https://github.com/BurntSushi/ripgrep),
[uv](https://github.com/astral-sh/uv), [Requests](https://github.com/psf/requests) e
[Flask](https://github.com/pallets/flask), e da questi progetti:

- [standard-readme](https://github.com/RichardLitt/standard-readme): ordine fisso delle sezioni, licenza in fondo
- [good-readme](https://github.com/evilmartians/agent-skills/blob/HEAD/skills/good-readme/SKILL.md) di Evil Martians: nessun dato inventato
- [readme-best-practices](https://github.com/Mindrally/skills/blob/HEAD/readme-best-practices/SKILL.md) di Mindrally: parole da evitare
- [humanizer](https://github.com/blader/humanizer): segni tipici della scrittura AI
- [ponytail](https://github.com/DietrichGebert/ponytail): niente che non serva

## Licenza

[MIT](LICENSE), Copyright 2026 GiulioCornelli.
