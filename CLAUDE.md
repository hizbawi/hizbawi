# CLAUDE.md

This file provides guidance for AI assistants working on this repository.

## Repository Overview

This is a **GitHub profile repository** (`hizbawi/hizbawi`). It is a special GitHub repository whose `README.md` is automatically displayed on the owner's public GitHub profile page at `github.com/hizbawi`.

The repository contains no source code, build system, tests, or dependencies. Its sole purpose is to maintain the GitHub profile README.

## Repository Structure

```
hizbawi/hizbawi
└── README.md    # GitHub profile README (displayed on github.com/hizbawi)
```

## Content

`README.md` is a GitHub profile introduction for `@hizbawi`, containing:
- Personal introduction
- Interests (building new things, data science)
- Current learning focus (Python and R)
- Collaboration interests (data science projects)
- Contact information (`hizbawi01@gmail.com`)
- Fun facts

## Development Workflow

Since this repository has no code, the workflow is simple:

1. Edit `README.md` directly
2. Commit with a clear message describing the profile change
3. Push to the appropriate branch

### Branching

- `master` — the main branch; changes here appear on the live GitHub profile
- Feature branches follow the pattern `claude/<descriptor>` for AI-assisted changes

### Commit Style

Use descriptive commit messages:
```
Update README: add new project interests
Update README: fix contact information
```

## Conventions

- **Markdown only**: All content is GitHub-flavored Markdown
- **Emoji usage**: The existing README uses GitHub emoji shortcodes (`:wave:`, etc.) — match this style if adding content
- **No code**: Do not add source code files, configuration files, or build artifacts to this repository
- **Keep it concise**: GitHub profile READMEs are most effective when brief and readable

## Key Facts for AI Assistants

- There are no tests to run
- There is no build process
- There are no linters or formatters to apply
- Changes are applied by editing `README.md` and committing
- The repository is intentionally minimal by design
