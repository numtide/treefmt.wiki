Welcome to the treefmt wiki!

## Languages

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
     """
 ]
 includes = ["*.sh"]
 excludes = []
```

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