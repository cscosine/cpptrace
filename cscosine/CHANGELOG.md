# Changelog of the cscosine fork of cpptrace

## v1.0.4-cs.3 (to tag once third_party_base_libs has built it)

- zstd from the package of third_party_base_libs (`CPPTRACE_USE_EXTERNAL_ZSTD`), no download at configure; the
  package config finds it for the consumers. libdwarf is still built inside cpptrace.

## v1.0.4-cs.2 (to tag once third_party_base_libs has built it)

- Our changes as a clean stack on upstream `v1.0.4`; the build is the same as cs.1.
- Upstream's `.github/` and `.gitignore` back as they are (Actions disabled on the repository instead).
- `cscosine/README.md`, this file.

## v1.0.4-cs.1

- Upstream 1.0.4, csCMake presets; Debug libraries with the d postfix; zstd and libdwarf found next to the installed package. The commit third_party_base_libs `v0.1.0-rc8` was built from (and the
  history of the fork before the clean stack).
