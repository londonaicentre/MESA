# Contributing to MESA

Everyone is welcome to contribute suggestions to MESA (bug reports, feature ideas and documentation fixes), and maintainers also contribute code through the workflow under [Development](#development).

## Ways to contribute

Open an issue on [londonaicentre/MESA](https://github.com/londonaicentre/MESA/issues) to report a bug, suggest a feature or point out a documentation problem.
A suggestion describes the change in words or pseudocode, as the licence grants no right to modify the software.

## What happens to code you share

Code shared in an issue or pull request is never merged or copied, due to licensing restrictions.
A maintainer writes any change independently, crediting the suggestion.
An NHS organisation that wants to contribute code directly can agree terms for it by emailing <gstt.ai-centre@nhs.net>.

## Ideas are given freely

Suggestions, and any code shared with them, are not treated as confidential, and sharing one creates no obligation to implement it, credit it beyond what is described here, or pay for it.

## Data

Issues, pull requests and examples contain no personal or sensitive data (e.g. patient records or real clinical text, even de-identified), credentials or model weights.
Examples are synthetic instead.

## Generative AI

Contributions are led solely by their human authors, who may use generative tools but direct the work, understand every line and are accountable for it, so that each change is owned by a person who can explain and maintain it.
Commits never name an agent as a co-author (e.g. in a `Co-Authored-By` trailer) and are never made by an agent acting alone.
Leading the work means the practice [VibeCert](https://vibecert.github.io) scores: questioning generated output, applying the project's guidelines to it, amending what is wrong, requesting it in units small enough to review and running the project's checks over it.

## Reporting a bug

A bug report gives the commit in use, what was done, what was expected and what happened instead.

## Suggesting a feature

A feature suggestion explains why it is needed and how it might work.

## Security

A security vulnerability is reported by email to <gstt.ai-centre@nhs.net>, never in an issue.

## Credit

A suggestion that is implemented is credited by GitHub handle in the pull request that implements it and in an Acknowledgements section of the README.
To be left out, say so on the issue.

## Conduct

Be respectful and constructive, as maintainers may hide or close anything that is not.

## Development

### Setup

```sh
git submodule update --init
uv sync
```

### Notebooks

A notebook is committed with every cell's output cleared, which the `nbstripout` filter in `.gitattributes` does on commit once `uv run nbstripout --install` has set it up in the clone.

### Workflow

Each change starts from an issue and is made on a branch named after its change (e.g. `feat/add-foo` for `feat: add foo`).
Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/) (`<type>(<optional scope>): <description>`), in lower case with a subject of at most 50 characters.
A pull request targets `main`, has a title in the same form, references its issue (e.g. `Closes #12`) and is squash merged with GitHub's default message.

### Review

A maintainer reviews each pull request, and each suggestion gets a response on its issue.
