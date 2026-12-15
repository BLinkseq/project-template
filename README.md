# project-template
blinkseq programming project templates, including documentation and continuous integration

## Setup
Click the "Use this template" button on the top-right of the screen. It will create a new repository linked to this one.
Once that's done, name it whatever you want, update this README accordingly, and start working.

## Documentation
The documentation is built on Astro and has configurations to be consistent with other BLink-seq projects. You will need
to update:
- the colors in `docs/style/colors.css` to create a simple palette for your project
- lines 2 and 4 in `docs/package.json` to be named after your project and it's version number
- replace placeholders on the landing page `docs/src/content/docs/index.mdx`

You will also need to make sure that the GitHub repository publishes the page from an Action. This is done by:
1. Going into Settings>>Pages
2. Under `Build and deployment>>Source`, select `GitHub Actions`


## Continuous integration
This template provides three GitHub Actions:

### documentation publishing
On a push when a file in `docs/` has been modified, the documentation will automatically rebuild. Disable with `[no docs]`

### package testing
On a push or pull request when a file outside of `docs/` has been modified, the package tests will trigger. Adjust as necessary for your package.

### package release
When a new version is tagged, it triggers the package to be bundled into a tarball that strips out anything unnecessary,
like the `.git` folder, test data, etc. It will also create a release, using the contents of `CHANGELOG.md` as the 
release notes. 
