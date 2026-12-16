Master source files for the course notes used in the *Logic* sequence offered by the [Department of Philosophy](https://philosophy.uchicago.edu) at the [University of Chicago](https://www.uchicago.edu). The main branch of this repo contains an always up-to-date, portable version of the notes. Section-specific course sites
can be generated from this repo using the [coursecraft](https://github.com/anubav/coursecraft) utilities.

## Reading  

The course notes are written in the extended [Pandoc](https://pandoc.org/MANUAL.html#pandocs-markdown) markdown syntax (with a few additional custom extensions) used by the open-source technical publishing system, [Quarto](https://quarto.org). Once Quarto has been [installed](https://quarto.org/docs/get-started/) on your system, the quickest way to render the course notes is to clone this repository and run the quarto command `preview`:

```
git clone https://github.com/anubav/logic-notes.git
cd logic-notes
quarto preview
```

Alternatively, you can render the notes and open the resulting static site using the command:

```
quarto render && open _book/index.html
```
The resulting site contains a complete and up-to-date version of the course notes. The notes can be navigated using the global and local content listings appearing in the left and right sidebars, respectively.  

### Solutions to Exercises

While the course notes includes several numbered exercises, solutions to these exercises are not included in this repository. A partial collection of solutions to selected exercises exists in a separate, private repository (primarily for the benefit of course instructors and students engaged in self-study). To request the repo url and access to this repository, please contact the [course administrators](mailto:anubav@uchicago.edu). Once access to this repository has been granted, solutions can be rendered by cloning the repo into the logic-notes directory and rendering the notes using the instructor render-profile:

``` 
cd logic-notes
git clone <logic-solutions repo url> solutions
quarto preview --profile instructor
```

Or:

```
quarto preview --profile instructor && open _book/index.html
```

The resulting site will include an additional appendix titled 'Solutions to Selected Exercises', where the solutions can be found.

## Editing

```
git clone <this repo>
cd logic-notes
quarto preview
```

That's it -- `quarto preview` renders everything in this repo (all
chapters and appendices), no profile needed. The instructor profile
(`--profile instructor`) adds a solutions appendix on top of this, but
requires cloning the private `logic-solutions` repo first; see
"Solutions" below.

### Conventions to know before editing by hand

- **One coarse file per chapter/appendix.** `chapters/01-....qmd`,
  `appendices/A-....qmd`. Don't split a chapter across multiple files --
  keeping it as one file is what lets Quarto resolve cross-references
  and citations while you preview, without needing a full book render.
- **Every revealable section needs a label.** A `##` heading that a
  course section might want to reveal/hide independently needs a
  `{#sec-<chapter-slug>-<heading-slug>}` label. `coursecraft` uses these
  labels to build each section's profile; an unlabeled `##` heading just
  travels along with whichever labeled section contains it.
- **`.lproof` blocks are raw text, not prose.** Each proof line must stay
  indented at least 4 spaces with its line number, on its own line. The
  formatting tool (see below) knows to leave these alone entirely --
  never hand-reformat one, and don't let a generic Markdown formatter
  (e.g. Prettier) touch this repo (see `.vscode/settings.json`).
- **Sentence-per-line formatting.** Files are formatted with one
  sentence per line (not column-wrapped) for clean git diffs. Turn on
  soft word-wrap in your editor for on-screen readability -- this
  doesn't change the file, just how it displays
  (`.vscode/settings.json` already does this for VS Code).
- **Exercises and inserts are shared, flat fragments**, pulled into
  chapters via `{{< include /exercises/name.qmd >}}` or
  `{{< include /inserts/... >}}`. A fragment file itself has no
  `{#sec-...}` label and isn't part of the chapter/section reveal
  scheme -- only whether an exercise is *assigned* is section-specific,
  and that's decided in a section's own `course.yaml`, not here.
  Every exercise include **must be wrapped** in a `:::{#exr-<name>}`
  div, where `<name>` exactly matches the fragment filename stem:
  ```
  :::: {#exr-modus-ponens}
  {{{< include /exercises/modus-ponens.qmd >}}}
  ::::
  ```
  This is what lets Quarto auto-number exercises book-wide and generate
  `@exr-modus-ponens` cross-references in homework files. `coursecraft
  validate-notes` enforces it.

## Formatting is automatic, not manual

Don't hand-format `.qmd` files. [`coursecraft`](https://github.com/anubav/coursecraft)
does it for you -- one-time setup per machine:
```
pip install git+https://github.com/anubav/coursecraft.git
```

- **On save** (VS Code, if you installed the *Run on Save* extension --
  see `.vscode/settings.json`): reformats the file you just saved.
- **On commit**: a pre-commit hook reformats staged files and stops the
  commit for review if anything changed. One-time setup:
  ```
  pip install pre-commit
  pre-commit install
  ```
- **In CI**: `.github/workflows/check-format.yml` fails a PR if any
  tracked `.qmd` file isn't already correctly formatted -- the backstop
  for anyone who edited without the hook installed.

`coursecraft` also has a `lint` command that checks for `##` headings
missing a `{#sec-...}` label (it reports, never guesses a name for
you):
```
coursecraft lint chapters/*.qmd appendices/*.qmd
```

## Solutions

Solutions live in a **separate, private** repository, `logic-solutions`,
and are never committed here. It contains the raw per-exercise solution
fragments plus a `solutions-appendix.qmd` that assembles them (with
cross-references back to each exercise). Clone it into `solutions/`
(already gitignored):

```
git clone <logic-solutions repo url> solutions
quarto preview --profile instructor
```

Once cloned, `--profile instructor` picks up `solutions/solutions-
appendix.qmd` automatically and renders it as an appendix -- nothing
else to configure. Without it, `--profile instructor` fails with a
clear "file not found" error rather than silently omitting the
appendix, so it's obvious when the private repo hasn't been cloned yet.

To request access to `logic-solutions`, contact the repo owner.

## Layout

```
chapters/       one coarse .qmd per chapter
appendices/     one coarse .qmd per appendix (letters), or flat files
exercises/      shared exercise-prompt fragments (flat)
inserts/        shared worked-example fragments
static/         images, audio
solutions/      gitignored -- private repo clones in here
assets/         styles, macros, fonts, header includes
_extensions/    vendored Quarto extensions (lproof)
coursecraft.yml portability manifest -- see the coursecraft docs
```
