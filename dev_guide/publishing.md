# Publishing

Information and guidelines related to publishing SlimeCore-loaded datapacks.

- [The `url` Manifest Key](#the-url-manifest-key)
- [The SlimeCore Badge](#the-slimecore-badge)
- [General Guidelines](#general-guidelines)
- [Publishing Platforms](#publishing-platforms)

## Publishing Model

SlimeCore supports a fully **decentralized** datapack publishing model. The only strict requirement that SlimeCore enforces is that you must be able to properly set the [`url`](#the-url-manifest-key) manifest key for your datapack.

Some publishing platforms (e.g. GitHub) give you control over direct download URLs, which makes setting `url` straightforward. However, some platforms only provide direct download URLs *after* release (making directly setting `url` infeasable)--if this is the case for your desired primary platform, consider the following options:
- Use a service other than your primary platform to provide a controlled download/mirror URL (e.g. publish primarily on Modrinth, but use GitHub releases to provide download URLs).
- Set `url` to a redirect URL that you control, then point the redirect to your datapack's actual direct download URL after releasing it. The redirect URL should only redirect *once*, and be active for at least as long as you intend the corresponding version of your datapack to be relevant.

While you are free to use any platform or method to publish, present, and distribute your datapack, see [General Guidelines](#general-guidelines)

## General Guidelines

With that said, it is strongly recommended to include the following in your datapack's primary information/landing page:
- The [SlimeCore badge](#the-slimecore-badge), or some indication that your datapack is SlimeCore-loaded (and the required SlimeCore version).
- The datapack's display name ([`display.name`](./full_guide.md#display) manifest key).
- The datapack's "identifier", in the format `<author_id>.<pack_id>`.
- If the datapack is intended as a [SlimeCore frontend](../admin_guide/key_concepts.md#frontend-datapacks):
    - The datapack's dependencies, their version requirements, and their download (or versions/releases) links should be explicitly provided.

See [Publishing Platforms](#publishing-platforms) for platform-specific guidelines.

## The SlimeCore Badge

The SlimeCore badge is a simple markdown badge that is used to indicate that your datapack is SlimeCore-loaded, as well as the SlimeCore version required to load it. The version of the SlimeCore badge used should match the version specified by your datapack's `loader_version` manifest key. 

The badge can be copied-and-pasted from [here](../BADGE.md). \
*The version of this badge will correspond to the SlimeCore version that these docs pertain to; see [releases](https://github.com/sixslimemc/slimecore_docs/releases) for all versions.*

## Publishing Platforms

Below are guidelines for the following common publishing platforms:
- GitHub
- Modrinth

If you are unsure of which publishing platform to use for your datapack(s), it is recommended to use one of these.

> To re-iterate, these are **guidelines** intended to help you get started, not strict rules. You should present and publish your datapack as you see fit.

### GitHub

#### Repository Organization

- One repository per datapack.
- Your publishing GitHub profile/organization name should matche your [`author_id`](./full_guide.md#author_id)--though it is understood this is not always individually desireable.
- If your publishing profile/organization name *does* match your `author_id`, then the repository name should just be the datapack's [`pack_id`](./full_guide.md#pack_id); otherwise, the repository name should be in the format `<author_id>.<pack_id>`.
- The contents of the repository should be the datapack itself (`pack.mcmeta` at the top level in the repository).

#### README.md
- The repository should have a `README.md` that includes (but is not limited to) the following:
    - The [SlimeCore badge](#the-slimecore-badge).
    - The datapack's display name ([`display.name`](./full_guide.md#display) manifest key).
    - The datapack's ID in the format `<author id>.<pack id>`.
    - A link to the datapack's info page ([`display.links.info`](./full_guide.md#display) manifest key) if applicable.
    - If the datapack is intended as a [SlimeCore frontend](../admin_guide/key_concepts.md#frontend-datapacks):
        - Dependencies, their versions, and download/version links should be explicitly provided.

#### Info/Wiki Page
- Datapack repositories should have a [Wiki Page](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages), and the datapack's [`display.links.info`](./full_guide.md#display) manifest key should point to this page.
- For datapacks with minimal docs/info needs, it may be sufficient to instead include such information entirely within the `README.md` file.


#### Releases
- Each public version of the datapack should have its own GitHub tagged release.
- Both the tag and release names should be in the format `v<major version>.<minor version>.<patch version>`.
- The "binary" attached to the release should be the zipped datapack with the name matching `<author id>.<pack id>.<major version>.<minor version>.<patch version>.zip`
    - This zip file should function correctly if put directly in a world's `datapacks/` folder; it should not have to be extracted.
    - The zip file should include things like the `README.md`, `docs/`, and `LICENSE.md` if applicable.
- The supported [pack format](https://minecraft.wiki/w/Pack_format) range should be indicated in release descriptions.

#### Manifest Data
- If using the recommended release format specified [above](#releases), the manifest [`url`](./full_guide.md#url) key should match the format `https://github.com/<username/org>/<repo>/releases/download/v<major version>.<minor version>.<patch version>/<author id>.<pack id>.<major version>.<minor version>.<patch version>.zip`.
- Unless you have a dedicated alternative, the [`display.links.info`](./full_guide.md#display) manifest key should point to the repository's main page (`https://github.com/<username/org>/<repo>`).
- The [`display.links.versions`](./full_guide.md#display) manifest key should point to the repository's "releases" page (`https://github.com/<username/org>/<repo>/releases`).

#### Alternative `url` Values
- If for whatever reason you do not use the release format specified [above](#releases), the general format of GitHub release direct download URLs are `https://github.com/<username/org>/<repo>/releases/download/<tag>/<file>`

## Publishing With Modrinth

> TODO: yea getting the manifest `url` using modrinth is crazy. Should def create a helper program.
