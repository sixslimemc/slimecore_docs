# Publishing Guidelines

SlimeCore supports a decentralized datapack publishing model, meaning developers are free to use any platform or method to publish, present, and distribute SlimeCore-loaded datapacks--as long the datapacks' [manifest](./full_guide.md#the-manifest) is properly set.

This page contains guidelines--not strict rules--for publishing your datapack.

- [General Guidelines](#general-guidelines)
    - [Setting `url`](#setting-url)
    - [SlimeCore Badge](#slimecore-badge)
- [Platform-Specific Guidelines](#platform-specific-guidelines)
    - [GitHub](#github)
    - [Modrinth](#modrinth)

## General Guidelines

Regardless of publishing method, you should include the following in your datapack's primary information/landing page:
- The [SlimeCore badge](#slimecore-badge), or some indication that the datapack is SlimeCore-loaded (and the required SlimeCore version).
- The datapack's display name ([`display.name`](./full_guide.md#display) manifest key).
- The datapack's "technical identifier", `<author_id>.<pack_id>`.
- If the datapack is intended as a [SlimeCore frontend](../admin_guide/key_concepts.md#frontend-datapacks):
    - The datapack's dependencies, their version requirements, and their download links. *(If the user is installing your datapack as a frontend, they likely do not have an existing frontend installed to provide such information on failed rebuild.)*

> See [this section](#platform-specific-guidelines) for platform-specific guidelines.

### Setting `url`

Some publishing platforms (e.g. GitHub) provide easily predeterminable download URLs, which makes setting [`url`]((./full_guide.md#url)) straightforward. However, some platforms do not (download URLs only available *after* release), making directly setting `url` infeasable; if this is the case for your desired primary platform, consider the following options:
- Use a service other than your primary platform to provide a predeterminable download/mirror URL (e.g. publish primarily on Modrinth, but use GitHub releases to provide download URLs).
- Set `url` to a redirect URL that you control, then point the redirect to your datapack's actual direct download URL after releasing it. The redirect URL should only redirect *once*, and be active for at least as long as you intend the corresponding version of your datapack to be relevant.

### SlimeCore Badge

[![Loaded With SlimeCore](https://img.shields.io/badge/Loaded%20With%20SlimeCore-0.3-51834c?style=flat&labelColor=639d5a)](https://github.com/sixslimemc/slimecore)

Shown above is the standard [shields.io](https://shields.io) badge that can be used to indicate a SlimeCore-loaded datapack. The version of the SlimeCore badge you use should match the version specified by your datapack's `loader_version` manifest key.

A raw file containing just the badge can be found [here](../BADGE.md).

> The specific version of the badge linked above corresponds to the SlimeCore version that these docs pertain to. See [releases](https://github.com/sixslimemc/slimecore_docs/releases) for all versions.

## Platform-Specific Guidelines

Below are guidelines for the following common publishing platforms:
- [GitHub](#github)
- [Modrinth](#modrinth)

If you are unsure of which publishing platform to use, choosing one of these is recommended; GitHub generally has the most straightforward process.

### GitHub

#### Repository Organization

- One repository per datapack.
- Your publishing GitHub profile/organization name should match your [`author_id`](./full_guide.md#author_id) *(though it is understood this is not always desireable)*.
- If your publishing profile/organization name does match your `author_id`, then the repository name should just be the datapack's [`pack_id`](./full_guide.md#pack_id); otherwise, the repository name should be in the format `<author_id>.<pack_id>`.
- The contents of the repository should be the datapack itself (`pack.mcmeta` at the top level in the repository).

#### README.md
- The repository should have a `README.md` that includes (but is not limited to) the following:
    - The [SlimeCore badge](#slimecore-badge).
    - The datapack's display name ([`display.name`](./full_guide.md#display) manifest key).
    - The datapack's ID in the format `<author id>.<pack id>`.
    - A link to the datapack's info page ([`display.links.info`](./full_guide.md#display) manifest key) if applicable.
    - If the datapack is intended as a [SlimeCore frontend](../admin_guide/key_concepts.md#frontend-datapacks):
        - Dependencies, their versions, and download/version links should be explicitly provided.

#### Wiki Page
- Datapack repositories should have a [GitHub wiki page](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) that serves as your datapack's main docs/information page.
    - Note that GitHub wiki page are their own repositories and are tracked independently of the original datapack's repository. If your datapack has significant differences between versions, your wiki should indicate what information is relevant to which datapack version.
- Alternatively, for datapacks with minimal docs/info needs, it may be sufficient to include such information entirely within the `README.md` file.


#### Releases
- Each public version of the datapack should have its own GitHub tagged release.
- Both the tag and release names should be in the format `v<major version>.<minor version>.<patch version>`.
- The "binary" attached to the release should be the zipped datapack with the name matching `<author id>.<pack id>.<major version>.<minor version>.<patch version>.zip`
    - This zip file should function as the datapack itself when put directly in a world's `datapacks/` folder; the downloading user should not have to extract anything.
- The supported [pack format](https://minecraft.wiki/w/Pack_format) range should be indicated in release descriptions.

#### Manifest Data
- [`url`](./full_guide.md#url):
    - If using the release format specified [above](#releases): `https://github.com/<profile>/<repo>/releases/download/v<major version>.<minor version>.<patch version>/<author id>.<pack id>.<major version>.<minor version>.<patch version>.zip`.
    - If not, the general direct download URL format for GitHub releases is: `https://github.com/<username/org>/<repo>/releases/download/<tag>/<file>`
- [`display.links.info`](./full_guide.md#display):
    - If using a GitHub wiki page as specified [above](#wiki-page): `https://github.com/<profile>/<repo>/wiki`.
    - Alternatively: `https://github.com/<profile>/<repo>` (repository main page), or an external information page.
- [`display.links.author`](./full_guide.md#display): `https://github.com/<profile>` (your GitHub profile page)
- [`display.links.versions`](./full_guide.md#display): `https://github.com/<profile>/<repo>/releases` (repository releases page)

### Modrinth

> TODO
