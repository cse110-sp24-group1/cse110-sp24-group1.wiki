## Overview

Our product and production methods heavily rely on Agile methodologies to allow things to run efficiently and properly. To assist our methods of experimentation via iteration we utilize key principles of CI/CD (continuous integration and continuous development) to streamline the developing and production processes of our code pushes and reviews. Our workflows are heavily nitpicked and utilized to it's full extent to ensure that we are not missing out on the full potential of the various actions. 

### Workflow Pipeline

**Continuous Integration**
* We used a linter called SuperLinter actions locally and through a workflow for HTML, CSS, JS, and Markdown. Linting helps keep code readable, formatted properly, and removes redundancies in code. This is important to ensure that our code is not only understandable from our internal developers but outside developers as well if they want to adapt our project for their own uses. 
* We use a image optimizer to ensure that all assets that are located on the repo are as optimized as possible without sacrificing image quality. In the long run, the saved memory adds up and improves website performance in terms of load and response time.
* We use a link validator to maintain valid and active links so that we do not lose valuable information that would be reopened in the future. This contributes to our resources being properly maintained without having to manually look at the code.
* For documentation purposes, we use JSDocs to automatically document all of our Javascript comments and function headers. Because of this automation process, we are able to access the resource live and allow anyone to understand our code methodologies and the purpose of each method. This encourages our internal developers to review the documentation and also ensure proper documentation when writing code, which progresses our team towards group code rather than individual code.
* We use a file tracker on our main protected branch, to ensure that all pushes and pull requests are accounted for. This allows for all types of activity within our repo to be tracked especially in our most important branch, the main branch. If we allow ourselves to backtrack through file changes and activity, our repo can stay organized and everyone on the team can stay updated and aware.

**Continuous Development** 
* For testing we use Jest and Puppeteer which allows for unit tests and end-to-end testing. These two processes are extremely crucial to the stability, performance, and availability of our app as we ensure that all code that is pushed into production is properly tested. By consistently testing and automating the process, we can keep track of any bugs in the code and ensure that we cover all the cover cases before it affects our users.
* For deployment and staging of commits, we have a 3-stage branch staging process for sprints and commits. For continuous deployment we have a dedicated branch management system to ensure that features and changes are pushed into protected branches and are tested properly before moving on to the primary deployment branch called main. We have a main branch and then split into two sub-branches called _frontend_ and _backend_. Furthermore all features and development is branched from those two branches and developed individually. We then handle all merges and development commits through PRS that are transferred back to the respective _frontend_ and _backend_ branch to be tested on and pass various workflow tests. After a sprint with testing and heavy evaluation, we would then merge the frontend and backend branch into main. This 3 step process allows us to keep our code stable and trackable as it has to go through multiple stages to finally reach production.
*  **All of our tests run locally but `tasks.tests.js` does not work on github actions workflow, so we are only including folders and notes in such automation.** 

### Workflow Process ###
1. **Linting** is done first locally through CLI and validated through all PRS for validation. The workflow is activated on push only on main files to ensure that all files that are directly pushed into the production branch is linted absolutely.
2. **Link validation** is secondly validated and tested on all pushes for every branch to ensure that all links are checked immediately to ensure that invalid resources are not used and can be corrected immediately to avoid loss of information.
3. **Image optimization** is thirdly triggered to ensure that implemented assets are optimized so that every branch is optimized to its fullest extent regardless of the levels of branches such that development is not negatively affected in performance.
4. **JSDocs documentation** is fourthly triggered and redevelops the HTML pages with all the documentations only on PRs to the main branch to avoid redundant and extra reconstruction of the resource page.
5. **File change checker** is the last workflow to trigger which tracks and logs all pushes and PRS to the main branch to ensure that all activity is tracked to the deployment branch.

### Actions Used
* [SuperLinter](https://github.com/super-linter/super-linter)
* [Calibre Image Optimizer](https://github.com/calibreapp/image-actions)
* [File Checker](https://github.com/marketplace/actions/changed-files)
* [JSDocs Actions](https://github.com/marketplace/actions/jsdoc-action)
* [Markdown Link Validator](https://github.com/marketplace/actions/markdown-link-check)

### Flowchart
![Pipeline Diagram](https://github.com/cse110-sp24-group1/cse110-sp24-group1/assets/102694075/f9821d23-c04b-4b35-af4a-ec8f47702ae8)

### Workflow Files
**SuperLinter**
```
name: Super-Linter

on:  # yamllint disable-line rule:truthy
  pull_request: null
  push:
    branches:
      - main

permissions: { }

jobs:
  build:
    name: Lint
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: read
      # To report GitHub Actions status checks
      statuses: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          # super-linter needs the full git history to get the
          # list of files that changed across commits
          fetch-depth: 0

      - name: Super-linter
        uses: super-linter/super-linter@v6.4.1  # x-release-please-version
        env:
          # To report GitHub Actions status checks
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          FILTER_REGEX_INCLUDE: .*src/.*
          IGNORE_GITIGNORED_FILES: true
          VALIDATE_CHECKOV: false
          VALIDATE_JSCPD: false
          VALIDATE_JAVASCRIPT_STANDARD: false
          LINTER_RULES_PATH: /
          VALIDATE_JAVASCRIPT_ES: false
          JAVASCRIPT_ES_CONFIG_FILE: .eslintrc.json
          
```
**Image Optimizer**
```
name: Compress Images
on:
  pull_request:
    # Run Image Actions when JPG, JPEG, PNG or WebP files are added or changed.
    # See https://help.github.com/en/actions/automating-your-workflow-with-github-actions/workflow-syntax-for-github-actions#onpushpull_requestpaths for reference.
    paths:
      - '**.jpg'
      - '**.jpeg'
      - '**.png'
      - '**.webp'
jobs:
  build:
    # Only run on Pull Requests within the same repository, and not from forks.
    if: github.event.pull_request.head.repo.full_name == github.repository
    name: calibreapp/image-actions
    permissions: write-all
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repo
        uses: actions/checkout@v4

      - name: Compress Images
        uses: calibreapp/image-actions@main
        with:
          # The `GITHUB_TOKEN` is automatically generated by GitHub and scoped only to the repository that is currently running the action. By default, the action can’t update Pull Requests initiated from forked repositories.
          # See https://docs.github.com/en/actions/reference/authentication-in-a-workflow and https://help.github.com/en/articles/virtual-environments-for-github-actions#token-permissions
          githubToken: ${{ secrets.GITHUB_TOKEN }}
```

**Link Validator**
```
name: Check Markdown links

on: push

jobs:
  markdown-link-check:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: gaurav-nelson/github-action-markdown-link-check@v1
```

**JSDocs**
```
name: Generate JSDoc

on:
  pull_request:
    branches:
      - main
      - PurichV-JSDocs
permissions:
        contents: write
jobs:
  build-docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4 # using version 4 of Actions
      - name: Checkout PR
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh pr checkout ${{ github.event.pull_request.number }}
      - name: JSDoc Generation # Generate the docs for JS info
        uses: andstor/jsdoc-action@v1.2.1
        with:
          source_dir: ./src
          recurse: true
          output_dir: ./docs
          config_file: jsdocs.json
          front_page: README.md
      - name: Commit JSDoc
        run: |
          git config user.name github-actions
          git config user.email github-actions@github.com
          git diff --quiet || (git add . && git commit -m "Documentation Generated")
          git push
```

**Changed Files**
```
name: CI

on:
  push:
    branches:
      - main

jobs:
  # -------------------------------------------------------------
  # Using GitHub's API is not supported for push events
  # -------------------------------------------------------------
  # 
  # ----------------------------------------------------------------------------------------------
  # Using local .git history
  # ----------------------------------------------------------------------------------------------
  # Event `push`: Compare the preceding remote commit -> to the current commit of the main branch 
  # ----------------------------------------------------------------------------------------------
  changed_files:
    runs-on: ubuntu-latest  # windows-latest || macos-latest
    name: Test changed-files
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # OR "2" -> To retrieve the preceding commit.

      - name: Get changed files
        id: changed-files
        uses: tj-actions/changed-files@v44
      # NOTE: `since_last_remote_commit: true` is implied by default and falls back to the previous local commit.

      - name: List all changed files
        env:
          ALL_CHANGED_FILES: ${{ steps.changed-files.outputs.all_changed_files }}
        run: |
          for file in ${ALL_CHANGED_FILES}; do
            echo "$file was changed"
          done
```
**Unit Tests**
```
name: Unit Tests 

on: 
    [push, pull_request]

jobs: # the things being executed
  tests: # the name of your status check, will become important when you do branch protection
    runs-on: ubuntu-latest # which device on Github's server that you are running the Actions on
    steps:
      - uses: actions/checkout@v4 # using version 4 of Actions
      - name: Install Dependencies
        run: npm install
      - name: Unit Test
        run: npm test -- src/tests/notes.test.js src/tests/folders.test.js 

```
