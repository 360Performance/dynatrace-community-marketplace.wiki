
The Community Marketplace is a Dynatrace app that installs, updates and uninstalls other community-provided Dynatrace apps. It lets the Dynatrace community share apps with each other, without everyone having to build them from source or passing around release bundles.

It was started by [360Performance](https://360performance.net) and is open to all Dynatrace enthusiasts. The apps in it are provided, shared and maintained by the community. The marketplace itself only finds and installs them.

**Contents**

- [Who it is for](#who-it-is-for)
- [What it provides](#what-it-provides)
- [Installing the marketplace](#installing-the-marketplace)
- [How to get access to the apps](#how-to-get-access-to-the-apps)
  - [Requesting Access to private Apps](#requesting-access-to-private-apps)
- [How to add your own app](#how-to-add-your-own-app)
- [Getting your Apps or Apps Collection added to the curated sources](#getting-your-apps-or-apps-collection-added-to-the-curated-sources)
- [Contributing and licence](#contributing-and-licence)

## Who it is for

- **Dynatrace users and administrators** who want to use community apps in their environment, keep them up to date and remove them again, from inside Dynatrace.
- **App builders** who want to share an app they built, without publishing it through another channel.
- **Teams with private apps** who want one place to install and update apps from their own private repositories.

## What it provides

- **Sources.** You add GitHub organisations, users or single repositories as sources. Sources contain repositories with Dynatrace Apps which follow some guidelines (see below). The marketplace scans them and lists the apps it finds, with icon, description, repository and latest release.
- **One-click install and update.** An app that is not installed shows **Install**. When a newer release exists, it shows **Update**.
- **Manage.** The apps installed in your environment, with their version, source and status. You can update them or uninstall them after a confirmation.
- **Curated list.** A list of sources maintained by hand in the [sources repository](https://github.com/360Performance/dynatrace-community-marketplace-sources). Curated sources are off by default and you switch them on yourself.
- **Check mark.** A release that carries a `marketplace-manifest.json` has passed the marketplace's checks. This is not a security review, so decide yourself which sources to trust.

## Installing the Marketplace

1. Download the zip from the [latest release](https://github.com/360Performance/dynatrace-community-marketplace/releases/latest). Don't unpack it.
2. In Dynatrace, open **Dynatrace Hub**, go to **Manage** and choose **Upload app**.
3. Open **Community Marketplace** from the launcher.

An environment administrator then needs to:

- allow `api.github.com` and the host GitHub redirects release downloads to (currently `release-assets.githubusercontent.com`) under **Settings → General → External requests**, and
- give the users the app's permissions, for example through an IAM policy for their group. The permissions are listed on the app's Help page.

After this first install, the marketplace can update itself: its own repository is added as a curated source. Press  **Update** if a new release of the marketplace shows up. The [README](https://github.com/360Performance/dynatrace-community-marketplace#readme) has the details.

## How to get Access to Apps

Which apps you can see depends on where their repositories are and if they can be scanned.

| App repository | What you need |
| --- | --- |
| **Curated** list of sources | These are repositories or organisations that have been added by the marketplace maintainers (e.g. the Marketplace App Repository itself. Very popular repositories might be included in the curated list. See also below how to get your apps listed. |
| **Public** on GitHub | Add the organisation, user or repository as a source, or switch on a curated source. A GitHub access token is generally not required but if you have an access token all repositories within an organisation will be scanned - even private ones.|
| **Private** on GitHub | The owner has to give you access to the repository. Add it as a source together with a GitHub access token that can read it. If the app maintainer decides to limit access to their repository you need to request a token from them (e.g. for beta test access or early access. |

### Requesting Access to Private Apps

If the maintainer of an App has not yet made it available to the public it does not show up in the install list even though you might have added the source for this app. In such cases you will need an access key which allows you to install the app. This key can be provided by the owner of the app.
Currently the best way to contact owners is by opening a Issue on the Community Marketplace GitHub Project.

[![Request App Access](https://img.shields.io/badge/Request_App_Access-2ea44f?style=for-the-badge)](https://github.com/360Performance/dynatrace-community-marketplace/issues/new?template=request-private-app-access.yml)

The button opens the issue form for access requests. Never put a token or other secret into the issue.

## How to Add Your Own App

The marketplace lists a repository (location hast to be configured in sources) when it meets these requirements. The repository layout beyond that doesn't matter, because what gets installed is the zip that `dt-app` builds.

| Requirement | Why |
| --- | --- |
| `app.config.json` (or `app.config.ts`) in the repository root | The scan only looks at the root. |
| `app.id` in the `my.` namespace, an `app.name` and an `app.version` like `1.2.3` | Only custom apps can be installed. |
| `app.description` of at most 80 characters | Dynatrace rejects longer ones. |
| A release tagged `v<version>` with the zip built by `dt-app` attached | The marketplace installs from the newest release that has a `.zip` asset. |
| Optional: an icon (svg, png or jpg, up to 40 KB), a `LICENSE` and a `README.md` | Shown in the list, and others need to know how they may use your app. |

Steps:

1. Build your app with `dt-app` and publish the zip as a GitHub release tagged `v<version>`.
2. (Recommended) Run the check action in your release workflow and attach the `marketplace-manifest.json` it writes to the release. The marketplace then shows a check mark next to the release.
3. Make the repository available to others: public, or private with access given to the people who should install it.
4. People add your repository (or your organisation) as a source. For a listing in the curated list, ask the maintainers through the [sources repository](https://github.com/360Performance/dynatrace-community-marketplace-sources).

A release workflow example, with the check action:

```yaml
- uses: actions/setup-node@v7
  with:
    node-version: "24"
- uses: 360Performance/dynatrace-community-marketplace/.github/actions/validate-app@<latest release tag>
  with:
    tag: ${{ github.ref_name }}
    build: "true"
# ...build the zip, then attach it together with the manifest:
- run: gh release create "$GITHUB_REF_NAME" out/*.zip marketplace-manifest.json --generate-notes
  env:
    GH_TOKEN: ${{ github.token }}
```
## Getting your Apps or Apps Collection added to the Curated Sources

If you are maintaining an app and want to add it to the curated list of sources please take a look at [this repository](https://github.com/360Performance/dynatrace-community-marketplace-sources) and open a pull request.
Once that has been approved your source will be used and visible for the community.

Not sure how to do that, or you would rather ask the maintainers to add it? Open a listing request with the button below. It opens the issue form for getting an app listed.

[![Request Listing](https://img.shields.io/badge/Request_Listing-2ea44f?style=for-the-badge)](https://github.com/360Performance/dynatrace-community-marketplace/issues/new?template=list-an-app.yml)

## Contributing and licence

Contributions are welcome. The marketplace is source-available under the [PolyForm Shield License 1.0.0](https://github.com/360Performance/dynatrace-community-marketplace/blob/main/LICENSE). You may use, change and share it, but you may not use it to provide a product or service that competes with it or with products 360Performance offers using it.
