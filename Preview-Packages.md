## Pull Requests 🚧

Feed URL: `https://aka.ms/forms-prs/index.json`

🚨 The Pull Request feed is automatically built from PRs that are submitted. They may contain untested features, unreviewed fixes, and code which has not been validated. It is important to understand these risks before pulling a package from the feed.

That said, the Pull Request feed is a great feed to help other developers test and review their features before they are added to the Toolkit. To find the appropriate package version, just check for the last successful build of the PR at the bottom of the page in the PR checks. You can expand it by clicking on `Show all checks` and then finding the version next to the `xamarin-forms-ci` check, as seen in the screenshot below.

**Note:** it is important to find the NuGet with **that exact version number**. Because these builds come from PRs, not all code is included in each of these PRs. The change you are looking for is **only** included in the NuGet with this exact version number.

![Expanded PR Checks with Build Number](images/Preview-Packages-PR-Checks.png)