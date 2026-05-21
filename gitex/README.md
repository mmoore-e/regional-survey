# Regional Survey Analysis

A bookdown project for presenting regional survey results.

## Project files

```
.
├── _bookdown.yml      # File order and output directory (docs/)
├── _output.yml        # Gitbook format settings
├── index.Rmd          # Preface and global knitr setup
├── 01-background.Rmd  # Chapter 1 (add more chapters as needed)
├── style.css          # Custom Lato font and clean styling
└── .nojekyll          # Tells GitHub Pages to skip Jekyll
```

## Building the book

1. Open the project in RStudio
2. Install bookdown if needed: `install.packages("bookdown")`
3. Click **Build → Build Book** or run in the console:
   ```r
   bookdown::render_book("index.Rmd")
   ```
4. Output is written to the `docs/` folder

## Adding a new chapter

1. Create a new `.Rmd` file (e.g. `02-methodology.Rmd`)
2. Start it with a `#` heading
3. Add the filename to `rmd_files` in `_bookdown.yml`
4. Rebuild

## Publishing to GitHub Pages

See instructions below for pushing via GitHub Desktop.
