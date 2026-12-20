# Publishing

Information and guidelines related to publishing SlimeCore-loaded datapacks.

- [The `url` Manifest Key](#the-url-manifest-key)
- [The SlimeCore Badge](#the-slimecore-badge)
- [General Guidelines](#general-guidelines)
- [Publishing Platforms](#publishing-platforms)

## General Guidelines

SlimeCore supports a fully **decentralized** datapack publishing model, meaning you are free to use any platform or method to publish, present, and distribute your datapacks--as long as you can properly set the [`url`](#the-url-manifest-key) manifest key.

That said, it is strongly advised to include the following in your datapack's primary information/landing page:
- The [SlimeCore badge](#the-slimecore-badge), or some indication that your datapack is SlimeCore-loaded (and the required SlimeCore version).
- The datapack's display name ([`display.name`](./full_guide.md#display) manifest key).
- The datapack's "identifier", in the format `<author_id>.<pack_id>`.
- If the datapack is intended as a [SlimeCore frontend](../admin_guide/key_concepts.md#frontend-datapacks):
    - The datapack's dependencies, their version requirements, and their download (or versions/releases) links should be explicitly provided.

See [this section](#platform-specific-guidelines) for platform-specific guidelines.

### Setting `url`

*For a general description of the `url` manifest key, see [this section](./full_guide.md#url).*

Some publishing platforms (e.g. GitHub) give you control over direct download URLs, which makes setting `url` straightforward. However, some platforms only provide direct download URLs *after* release (making directly setting `url` infeasable)--if this is the case for your desired primary platform, consider the following options:
- Use a service other than your primary platform to provide a controlled download/mirror URL (e.g. publish primarily on Modrinth, but use GitHub releases to provide download URLs).
- Set `url` to a redirect URL that you control, then point the redirect to your datapack's actual direct download URL after releasing it. The redirect URL should only redirect *once*, and be active for at least as long as you intend the corresponding version of your datapack to be relevant.

### The SlimeCore Badge

The SlimeCore badge is a simple markdown badge that is used to indicate that your datapack is SlimeCore-loaded, as well as the SlimeCore version required to load it. The version of the SlimeCore badge used should match the version specified by your datapack's `loader_version` manifest key. 

The badge can be copied-and-pasted from [here](../BADGE.md). \
*The version of this badge will correspond to the SlimeCore version that these docs pertain to; see [releases](https://github.com/sixslimemc/slimecore_docs/releases) for all versions.*

## Platform-Specific Guidelines

Below are guidelines for the following common publishing platforms:
- GitHub
- Modrinth

If you are unsure of which publishing platform to use, it is recommended to use one of these.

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

#### Wiki Page
- Datapack repositories should have a [GitHub wiki page](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) that serves as your datapack's main docs/information page.
    - Note that GitHub wiki page are their own repositories and are tracked independently of the original datapack's repository. If your datapack has significant differences between versions, your wiki should indicate what information is relevant to which datapack version.
- Alternatively, for datapacks with minimal docs/info needs, it may be sufficient to include such information entirely within the `README.md` file.


#### Releases
- Each public version of the datapack should have its own GitHub tagged release.
- Both the tag and release names should be in the format `v<major version>.<minor version>.<patch version>`.
- The "binary" attached to the release should be the zipped datapack with the name matching `<author id>.<pack id>.<major version>.<minor version>.<patch version>.zip`
    - This zip file should function as a datapack itself if put directly in a world's `datapacks/` folder; it should not have to be extracted.
    - The zip file should include things like the `README.md` and `LICENSE` if applicable.
- The supported [pack format](https://minecraft.wiki/w/Pack_format) range should be indicated in release descriptions.

#### Manifest Data
- [`url`](./full_guide.md#url):
    - If using the release format specified [above](#releases): `https://github.com/<profile>/<repo>/releases/download/v<major version>.<minor version>.<patch version>/<author id>.<pack id>.<major version>.<minor version>.<patch version>.zip`.
    - If not, the general direct download URL format for GitHub releases is: `https://github.com/<username/org>/<repo>/releases/download/<tag>/<file>`
- [`display.links.info`](./full_guide.md#display):
    - If using a GitHub wiki page as specified [above](#wiki-page): `https://github.com/<profile>/<repo>/wiki`.
    - If not: `https://github.com/<profile>/<repo>` (repository main page) or your external information page.
- [`display.links.author`](./full_guide.md#display): `https://github.com/<profile>` (GitHub profile page)
- [`display.links.versions`](./full_guide.md#display): `https://github.com/<profile>/<repo>/releases` (Repository releases page)

#### Alternative `url` Values
- If for whatever reason you do not use the release format specified [above](#releases), the general format of GitHub release direct download URLs are 

## Publishing With Modrinth

> TODO: yea getting the manifest `url` using modrinth is crazy. Should def create a helper program.
