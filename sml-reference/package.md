# Package

Package files enable you to define additional Git repositories whose
objects can be used in the current repository. This enables you to share
individual objects (such as dimensions) across multiple models.

Sample `package` file:

```yaml
version: 1
packages:
  - name: shared
    url: https://github.com/company/shared
    branch: main
    version: latest
  - name: shared2
    url: https://github.com/company/shared2
    branch: main
    version: commit:f35ce2d975cee7c8d95f9e4c93ef4946089950fd
```

# Entity Relationships

```mermaid
classDiagram
Packages *-- Package : Contains
    class Packages{
      int version
      Array~Package~ packages
    }
    class Package{
      String name
      String url
      String branch
      String version
    }
```

# Package Properties

## version

- **Type:** number
- **Required:** Y

The schema version for the file. The value of this property should be
`1`.

## packages

- **Type:** array
- **Required:** Y

A list of the Git repositories that the current repository can use
objects from.

`package` supports the following properties:

- `name`: String, required. The name of the repository.
- `url`: String, required. The URL for the repository.
- `branch`: String, required. The specific branch from the repository to
  use.
- `version`: String, required. The commit of the branch to use. Supported
  values:
  - `latest`: use the latest commit of `branch`. The package follows the
    branch: syncing the repository pulls the new commits of the package.
  - `commit:` followed by 8-40 hexadecimal characters (`0-9`, `a-f`,
    `A-F`), for example `commit:f35ce2d975cee7c8d95f9e4c93ef4946089950fd`:
    use this specific commit. The package is pinned: it stays on this
    commit when `branch` gets new commits, and syncing the repository
    doesn't move it. To use another commit, change `version` in the
    package file.
