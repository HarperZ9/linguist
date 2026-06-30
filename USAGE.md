# Usage

This repository is a fork of GitHub Linguist used to stage and verify BuildLang language-detection changes.

Current public naming:

- Language: BuildLang
- Compiler command: `buildc`
- Source extension: `.bld`

## Install

Use the upstream Linguist setup path:

```bash
script/bootstrap
```

Or install the published upstream gem when you only need normal Linguist behavior:

```bash
gem install github-linguist
```

## Run

Analyze the current repository:

```bash
bundle exec bin/github-linguist --breakdown
```

Analyze another checkout:

```bash
bundle exec bin/github-linguist C:/path/to/project --breakdown
```

## Verify

Run the upstream test suite before behavior changes:

```bash
bundle exec rake test
```

Run classifier validation when samples, heuristics, or grammars change:

```bash
bundle exec script/cross-validation --test
```

Run the public delivery sweep before publishing fork-facing documentation:

```bash
python -m public_surface_sweeper . --summary
```

## BuildLang Change Contract

BuildLang support must be evidence-backed. Keep `lib/linguist/languages.yml`, samples, heuristics, and tests aligned. Use `.bld` for current public samples and reserve old Quanta naming only for historical compatibility notes.
