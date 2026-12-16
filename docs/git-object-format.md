# Git object format (sha1 or sha256)

The `git_object_format` question records which hash algorithm the project's git repository uses (`git rev-parse --show-object-format`). It does not create the repository. It only decides whether mise sets `GIT_DEFAULT_HASH=sha256`, which `copier update` needs to build its temporary repositories. Without it, an update in a sha256 repository fails with "wrong index v2 file size".

This page is the source of truth for all of Kyle's templates. Other template READMEs link here.

## Pick at creation

Default to `sha1`. Choose `sha256` only when you want 64-character object IDs and accept the costs below. Both ends must agree:

```sh
git init --object-format=sha256 your-project-name
copier copy gh:kyleking/my_go_template your-project-name --data git_object_format=sha256
```

On GitHub, choose SHA-256 in the new repository form. [GitHub docs](https://github.com/github/docs/blob/main/content/repositories/creating-and-managing-repositories/about-repositories.md) mark SHA-256 repositories as public preview, so the feature can change. Git 2.30 or later is required, and 2.41 or later to clone an empty sha256 repository.

## Switch later

A sha1 repository cannot become sha256 in place. GitHub states "You can't change a repository's hash algorithm after you create it", and git states that changing `extensions.objectFormat` after init "will not work and will produce hard-to-diagnose issues". Git's `extensions.compatObjectFormat` is documented as incomplete, for development only, and "not designed to be enabled by end users".

The only route is a history rewrite into a new repository:

```sh
git init --object-format=sha256 new-repo
git -C old-repo fast-export --all | git -C new-repo fast-import
```

What it costs:

- Every commit and tag hash changes, so hashes in changelogs, issues, and chat point at nothing
- Signed commits and signed tags no longer verify, because the signature covers the old hashes
- Git cannot fetch or push between the two formats ("mismatched algorithms")
- GitHub clones and forks keep the original algorithm, so every collaborator must re-clone and every fork is stranded
- Open PRs, issues, stars, and releases stay on the old repository, because the new one is a different repository
- Set `git_object_format: sha256` in `.copier-answers.yml` and run `copier update` with `GIT_DEFAULT_HASH=sha256`

## Tool support seen so far

- copier needs `GIT_DEFAULT_HASH=sha256` (the template sets it in mise)
- hk needs 2.17.0 or later to open sha256 repositories
- goreleaser ran in GitHub CI from a sha256 repository (taime-keeper v0.1.3)
- Scripts that assume 40-character IDs break, so use `git rev-parse --short` and `--show-object-format`

## What was verified

Verified with git 2.56.1: flipping the extension on an existing repository corrupts it (`unknown index entry format`), `fast-export | fast-import` into a sha256 repository produces new hashes and a valid annotated tag, and a sha256 repository refuses to fetch from a sha1 one. Not verified: `compatObjectFormat` (the local git build has no Rust support and refuses the setting), signature behavior through `fast-import`, and any GitHub changelog entry (only the docs page was found).
