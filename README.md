# LazyVim Tree-sitter Parsers

Precompiled Tree-sitter parsers for use with LazyVim.

These `.so` files allow syntax highlighting without compiling parsers locally.
Useful on 42 school machines where building parsers fails due to system
library mismatches.

## Installation

Clone directly into Neovim's parser directory:

```bash
git clone https://github.com/<username>/nvim-language-parsers.git \
~/.local/share/nvim/site/parser
```

Restart Neovim and Tree-sitter highlighting should work immediately.
