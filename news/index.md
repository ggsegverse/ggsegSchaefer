# Changelog

## ggsegSchaefer 3.0.3

- The package describes itself as part of the ggsegverse

## ggsegSchaefer 3.0.2

- `region` drops the tokens that name no structure – a hemisphere left
  inside the name, and generic filler like `region`, `parcel` and
  `7networks`. Where the hemisphere was in the name, `region` now groups
  the two sides instead of splitting them
- Auto-derived `display` names are readable: separators become spaces
  and the result is title-cased. Acronyms and designations keep the
  source’s own casing, and a curated `display` is untouched
- `label` is unchanged, so anything keyed on it – as it should be – is
  unaffected

## ggsegSchaefer 3.0.1

- The package describes itself as part of the ggsegverse

## ggsegSchaefer 3.0.0

- All `schaefer7_*` and `schaefer17_*` parcellations are rebuilt with
  the current ggseg.extra pipeline as S7 `ggseg_atlas` objects; `region`
  now follows the label/region/display contract and `display` keeps the
  source spelling. The geometry is also polished (simplified and
  smoothed), which makes the package markedly smaller. Requires
  ggseg.formats \>= 0.0.4.9073.
