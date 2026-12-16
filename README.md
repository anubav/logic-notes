Master source files for the course notes used in the *Logic* sequence offered by the [Department of Philosophy](https://philosophy.uchicago.edu) at the [University of Chicago](https://www.uchicago.edu). The main branch of this repo contains an always up-to-date, portable version of the notes. Section-specific course sites
can be generated from this repo using the [coursecraft](https://github.com/anubav/coursecraft) utilities.

## Reading  

> **Note:** The following instructions assume familiarity with basic git commands. If you're new to git and source control, see [GitHub's quickstart guide](https://docs.github.com/en/get-started/quickstart).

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
The resulting site contains a complete and up-to-date version of the course notes. The notes can be navigated using the global and local content listings appearing in the left and right sidebars.  

### Solutions to Exercises

While the course notes includes several numbered exercises, solutions to these exercises are not included in this repository. For the benefit of course instructors and students engages in self-study, a partial collection of solutions  exists in a separate, private repository. To request access to the solutions repository, please contact the [course administrators](mailto:anubav@uchicago.edu). Once access has been granted, solutions can be rendered by cloning the solutions repo into the logic-notes directory and rendering the notes using the instructor render-profile:

``` 
cd logic-notes
git clone <logic-solutions repo url> solutions
quarto preview --profile instructor
```

Or:

```
quarto preview --profile instructor && open _book/index.html
```

The resulting site will include an additional appendix titled 'Solutions to Selected Exercises'.

## Editing

It is our hope that these course notes will undergo continual improvement through an ongoing collaborative process of revision. We therefore encourage all users to make any corrections, edits, or updates to the notes that improve the content of the material. For quality control, pull requests into the main branch must be approved by course administrators or other authorized users and a pull request will fail a CI check if any tracked file is not correctly formatted. 

It is strongly recommended that all editors use the [Visual Studio Code](https://code.visualstudio.com) editor and that edits be made in accordance with the following workflow:

### One-Time Initial Setup

1. Install the [coursecraft](https://github.com/anubav/coursecraft) cli, which includes auto-formatting and validation tools:
  ```
  pip install git+https://github.com/anubav/coursecraft.git
  ```
  
2. In VS Code, install the [Run on Save](https://marketplace.visualstudio.com/items?itemName=emeraldwalk.RunOnSave) extension. When you save a `.qmd` file, it will automatically be reformatted with semantic line breaks (one sentence per line) to ensure clean git diffs.

3. Fork the [logic-notes](https://github.com/anubav/logic-notes) repo by clicking the fork button on the top-right corner of the repository's page. This will create your own personal copy of the repo under your GitHub account. Clone the forked repo:
  ```
  git clone https://github.com/<your-username>/logic-notes.git
  cd logic-notes
  ```

4. Install the pre-commit framework to halt commits that fail formatting validation:
  ```
  pip install pre-commit
  pre-commit install
  ```

### Make Edits

5. Open the notes directory in the forked repo in VS Code and edit the files in accordance with the [editing conventions](#editing-conventions) outlined below.
  ```
  code .
  ```

6. Periodically, commit and push changes to the fork, either using the [built-in source control support in VS Code](https://code.visualstudio.com/docs/sourcecontrol/quickstart), or manually using the git cli:
  ```
  git add -A
  git commit -m "<brief description of changes made>"
  git push
  ```

### Pull Request 

7. Once all changes have been made to the fork, create a pull request by visiting the forked repo page on GitHub and clicking "Compare & pull request". This opens a pull request against the upstream [logic-notes](https://github.com/anubav/logic-notes) repo on the main branch. The pull request will get reviewed and either approved or rejected by the course administrators. 


## Editing Conventions

### File Structure

Files in the logic-notes repo should be organized according to the following directory structure:

```
chapters/                               
├── 01-<chapter-01-name>.qmd
├── 02-<chapter-02-name>.qmd
.
.   (one .qmd file per chapter)
.
appendices/
├── A-<appendix-A-name>.qmd
└── B-<appendix-B-name>.qmd
.
.   (one .qmd file per appendix)
.
exercises/
├── <first-exercise-name>.qmd
└── <second-exercise-name>.qmd
.
.   (one .qmd file per exercise - flat, not separated by chapter)
.
inserts/
├── <insert-01-name>/
│   ├── <insert-01-name>-<part-01-name>.qmd
│   └── <insert-01-name>-<part-02-name>.qmd
│   .
│   .   (one .qmd file per insert part)
│   .
├── <insert-02-name>/
│   ├── <insert-02-name>-<part-01-name>.qmd
│   └── <insert-02-name>-<part-02-name>.qmd
│   .
│   .   (one .qmd file per insert part)
│   .
.
.   (one folder per insert - flat, not separated by chapter)
.
static/
├── audio/
│   ├── <audio-file-01>.mp3
│   └── <audio-file-02>.mp4
│   .
│   .   (flat, not separated by chapter)
│   .
├── images/
│   ├── <img-file-01>.png
│   └── <img-file-02>.svg
│   .
│   .   (flat, not separated by chapter)
assets/         (styles, macros, fonts, header includes) *DO NOT EDIT*
_extensions/    (vendored Quarto extensions, e.g., formula) *DO NOT EDIT*
coursecraft.yml (portability manifest, see coursecraft documentation) *DO NOT EDIT*
      
```


```
chapters/       one .qmd file per chapter
appendices/     one .qmd file per appendix
exercises/      one .qmd file per exercise (flat - not separated by chapter)
inserts/        shared worked-example fragments
static/         images, audio
solutions/      gitignored -- private repo clones in here
assets/         styles, macros, fonts, header includes
_extensions/    vendored Quarto extensions (lproof)
coursecraft.yml portability manifest -- see the coursecraft docs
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
