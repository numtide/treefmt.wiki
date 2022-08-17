Welcome to the treefmt wiki!

## Languages

### elm

```
[formatter.elm]
command = "elm-format"
options = ["--yes"]
includes = ["*.elm"]
```

### nix

```
[formatter.nix]
command = "alejandra"
includes = ["*.nix"]
```

### haskell

```
[formatter.haskell]
command = "cabal-fmt"
options = ["--inplace"]
includes = ["*.cabal"]
````

```
[formatter.haskell]
command = "ormolu"
options = [
    "--ghc-opt", "-XBangPatterns",
    "--ghc-opt", "-XPatternSynonyms",
    "--ghc-opt", "-XTypeApplications",
    "--mode", "inplace",
    "--check-idempotence",
]
includes = ["*.hs"]
```

### go

```
[formatter.golang]
command = "gofumpt"
options = ["-w"]
includes = ["*.go"]
```

### python

```
[formatter.python]
command = "black"
includes = ["*.py"]
```

### rust

```
[formatter.rust]
command = "rustfmt"
options = ["--edition", "2018"]
includes = ["*.rs"]
```

### clojure

```
[formatter.clojure]
command = "sh"
options = [
  "-euc",
  """
  clj-kondo --lint "$@"
"""
]
includes = ["*.clj"]
```

### shell
```
[formatter.shell]
command = "sh"
options = [
    "-eucx",
    """
# This is a bug in treefmt, the script should not be called without arguments
if [[ $# -le 0 ]]; then exit 0; fi
# First shellcheck
shellcheck --external-sources --source-path=SCRIPTDIR "$@"
# Then format
shfmt -i 2 -s -w "$@"
    """,
    "--", # bash swallows the second argument when using -c
]
includes = ["*.sh"]
excludes = []
```

### frontend langs, markdown, and friends (html/css/js etc.)

```
[formatter.prettier]
command = "prettier"
options = ["--write"]
includes = [
    "*.css",
    "*.html",
    "*.js",
    "*.json",
    "*.jsx",
    "*.md",
    "*.mdx",
    "*.scss",
    "*.ts",
]
```

### terraform

```
[formatter.terraform]
# Terraform fmt only takes one file at the time so we create a wrapper.
# See https://github.com/numtide/treefmt/issues/97
command = "/bin/sh"
options = [
    "-euc",
    """
for f in "$@"; do
  terraform fmt "$f"
done
    """,
    "--",
]
includes = ["*.tf"]
```

## Using treefmt in a nix-build

```nix
{ src # src should point to the project to check the format for
, runCommandNoCC
, shfmt
, rustfmt
, treefmt
}:
runCommandNoCC "treefmt" {
  # add all your formatters here
  nativeBuildInputs = [ shfmt rustfmt treefmt ];
} ''
  # keep timestamps so that treefmt is able to detect mtime changes
  cp --no-preserve=mode --preserve=timestamps -r ${src} source
  cd source
  HOME=$TMPDIR treefmt --fail-on-change
  touch $out
''
```