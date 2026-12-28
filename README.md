# libvterm, with dim

[libvterm](https://www.leonerd.org.uk/code/libvterm) plus dim text (SGR 2),
which upstream drops. Forked from [neovim/libvterm](https://github.com/neovim/libvterm),
whose `mirror` branch is an exact copy of upstream.

- `VTermScreenCellAttrs` has a `dim` bit, `VTermAttr` has `VTERM_ATTR_DIM`, and
  `VTermAttrMask` has `VTERM_ATTR_DIM_MASK`.
- SGR 22 ends both bold and dim.
- Each addition comes last or in a spare bit, so programs built against 0.3.3 still run.

On Arch, `cd arch && makepkg -si` builds the last commit and replaces the
`libvterm` package with `libvterm-dim`.
