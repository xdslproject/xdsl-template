# xdsl-template

A template for projects using xDSL.

## Usage

### Create a new project

Use [sync-template](https://github.com/XXCC-Unicorn-Press/sync-template) to create a project from this template:

```bash
uvx sync-template init gh:xdslproject/xdsl-template my-new-project
cd my-new-project
```

To add the template remote to an existing repository instead:

```bash
cd my-existing-repo
uvx sync-template init gh:xdslproject/xdsl-template --existing
```

### Customize the project

1. Pick a name for your project
2. Fill in the blanks:
   - Rename `src/xdsltemplate` to `src/projectname`
   - Find all instances of "TODO: " in the project and complete them

     | File | Item to replace | Content |
     | ---- | --------------- | ------- |
     | `mkdocs.yml` | `site_name` | Documentation website title |
     | `mkdocs.yml` | `site_author` | Documentation website authors |
     | `mkdocs.yml` | `copyright` | Documentation website copyright |
     | `mkdocs.yml` | `repo_name` | Project name |
     | `mkdocs.yml` | `repo_url` | Project repository URL |
     | `mkdocs.yml` | `extra.social.link` | Project repository/organisation URL |
     | `pyproject.toml` | `project.name` | Project name |
     | `pyproject.toml` | `project.description` | Project description |
     | `pyproject.toml` | `project.authors` | Project authors |
     | `pyproject.toml` | `project.urls.Homepage` | Project homepage URL |
     | `pyproject.toml` | `project.urls.Source Code` | Project repository URL |
     | `pyproject.toml` | `project.urls.Issue Tracker` | Project issue tracker URL |
     | `docs.yml` | `on` | Uncomment to automatically deploy documentation site |
     | `src/xdsltemplate/__init__.py` | `name` | Replace with name of the project |
     | `src/xdsltemplate/` | Directory name | Replace with name of the project |

3. Run `make install` to set up your environment

### Sync template updates

When the template has updates, sync them into your project:

```bash
make sync
```

To run this command you will need to have a file `.template-sync-point` which records
the last commit of the template you have pulled in changes from. `make sync` will then
keep this file up to date. After running this, fix any merge conflicts and commit.

### Publish to PyPI

The [publishing workflow](.github/workflows/pythonpublish.yml) builds and uploads
your package when you publish a GitHub release. To set it up for your project:

1. Customize the package name and metadata in `pyproject.toml` as described above.
2. Create a GitHub Actions [environment named `pypi`](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).
3. Configure a PyPI Trusted Publisher for a [new project](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/)
   or an [existing project](https://docs.pypi.org/trusted-publishers/adding-a-publisher/).
   Use your repository owner and name, workflow filename `pythonpublish.yml`, and
   environment name `pypi`. For a new project, use the `project.name` from
   `pyproject.toml` as the PyPI project name. No API token secret is needed.
4. [Publish a GitHub release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
   with a version tag such as `v0.1.0`. The package version is derived from the tag
   by [hatch-vcs](https://github.com/ofek/hatch-vcs). Pushing a tag alone does not trigger publishing.

## Example project structure

```text
.
├── docs/
│   ├── index.md              # Hand-written documentation splash page
│   └── reference.md          # Auto-generated source code documentation
├── src/
│   └── xdsltemplate/         # Project source code:
│       ├── dialects/         # - xDSL dialect implementations
│       ├── frontend/         # - Parsing and lexing implementations
│       ├── interpreters/     # - Interpreter implementations
│       └── transforms/       # - Rewriting transformation implementations
└── tests/                    # All tests, both pytest and filecheck
    └── filecheck/            # filecheck .mlir files
```

## Developer features for free

- Developer tools including auto-formatting, linting, and type-checking as both
  pre-commit hooks and GitHub Actions.
- Testing through both pytest and LLVM filecheck
- Documentation website, optionally deployed to GitHub pages
