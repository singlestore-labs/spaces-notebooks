# SingleStore Spaces Contributing Guide

First, please fork this repo and commit your changes to the forked repo. From there make a Pull Request with your notebook submission keeping the following in mind:


## Key Requirements

First, you should check whether this notebook can be run using a Free Shared Tier instance. This is ideal for scenarios requiring few tables (<10), pipelines (<10) and less than 1GB of compressed storage. See the [limitations](https://docs.singlestore.com/cloud/shared-edition/) to determine if your notebook can be run on a Free Shared Tier database.

If your database can be run using the Free Shared Tier (Starter Workspace), you must:
1. Mention this using a Markdown cell at the top of the notebook. See [example](https://www.singlestore.com/spaces/mongo-atlas-single-store-kai/). You should explicitly state that this notebook can run on both the Starter and Standard Workspaces.
2. Add "starter" to the tags in the meta.toml file below.
3. Use the following syntax when creating OR dropping your database. NOTE: When you create a Starter Workspace, a database is automatically created for it. Starter Workspaces are limited to one database. The only way you can drop the auto-created database linked to the Starter Workspace is by terminating the Workspace altogether.

```python
shared_tier_check = %sql show variables like 'is_shared_tier'
if not shared_tier_check or shared_tier_check[0][1] == 'OFF':
    %sql DROP DATABASE IF EXISTS your_database_name;
    %sql CREATE DATABASE your_database_name
```

4. At the end of the notebook, you should do the same check when cleaning up any databases created.

```python
shared_tier_check = %sql show variables like 'is_shared_tier'
if not shared_tier_check or shared_tier_check[0][1] == 'OFF':
    %sql DROP DATABASE IF EXISTS your_database_name;
```


If your database can only be run using Standard workspaces, you must:
1. Mention this using a Markdown cell at the top of the notebook. See [example](https://www.singlestore.com/spaces/ingest-data-from-confluent-cloud-kafka/). You should explicitly state that this notebook can run only on Standard Workspaces.
2. Add "advanced" to the tags in the meta.toml file below.



## File structure

To add a new space you should create a new folder inside `/notebooks`.

Here are some requirements for the file structure:

1. Folder name must use `kebab-case`
2. Folder must contain a Jupyter Notebook called `notebook.ipynb`
3. Folder must contain a `meta.toml` file which holds information about your SingleStore Space. See below for the structure of this file.

### `meta.toml` file

Your `meta.toml` file should have a `[meta]` section with the following keys:

- title: string
- description: string (optional)
- difficulty: "beginner", "intermediate" or "advanced"
- tags: string[] (optional)
- icon: string. You don't need to reference the extension. See full list of icon names [here](https://github.com/singlestore-labs/spaces-notebooks/tree/master/common/images/header-icons)
- destinations: list of strings. For now set it to ["spaces"].
- minimum_tier: If this notebook can be run on our free shared tier, please use "free-shared". Else use "standard"

Example:

```toml
[meta]
title="Atlas & Kai for Mongo Side-by-Side"
description="Compare performance on same code from simple to more complex queries"
difficulty="beginner"
tags=["mongodb", "kai"]
destinations=["spaces"]
icon="database"
minimum_tier="free-shared"
```


## Pre-commit checks on the clone of this repo

The CI pipeline in this repo runs a bunch of validation checks and code reformatting with pre-commit checks. If you don't install those checks in your clone of the repo, the code will likely never pass. To install the pre-commit tool in your clone run the following from your clone directory. This will force the checks before you can push.

You will need to develop your notebooks using Python 3.11 or higher. By default, Notebooks developed on SingleStore will be using this version of Python. This is required for the pre-commit checks to run:

```bash
pip3 install pre-commit==3.7.1
pre-commit install
```

The checks run automatically when you attempt to commit, but you can run them manually as well with the following:
```bash
pre-commit run --all-files
```


## Releasing and deploying (maintainers)

Merging to `master` does **not** publish anything automatically. Spaces only picks up new notebooks when a maintainer runs the workflows below, so merged changes stay out of Spaces until you choose to release them.

| Workflow | What it does |
| --- | --- |
| [`release-samples.yml`](.github/workflows/release-samples.yml) | Creates a `v<timestamp>` tag and GitHub release for the current `master` commit, with the stripped and full notebook zips attached. |
| [`deploy-bifrost.yml`](.github/workflows/deploy-bifrost.yml) | Triggers the production bifrost deployment pipeline on GitLab. |

Both are `workflow_dispatch` only and are independent of each other. Run the release first, wait for it to succeed (`gh run list`), then run the deploy:

```bash
gh workflow run release-samples.yml --ref master
gh workflow run deploy-bifrost.yml --ref master
```

(or use the **Run workflow** button in the **Actions** tab.) Each workflow checks whoever started or re-ran it against the [CODEOWNERS](CODEOWNERS) file and fails for anyone not listed, or for any ref other than `master`. To change who can release, update CODEOWNERS.

### Pinned releases

Some internal consumers pin to a specific release tag and the SHA-256 of that release's `notebooks-stripped.zip`. A new release is not picked up by them until the owning team updates that pin, so after releasing, hand the tag and hash to them through the internal process.

1. Run the release and deploy as described above, and wait for both to succeed.
2. Find the new tag (for example `gh release list --limit 1`) and confirm it points at the `master` commit you intended to release:
   ```bash
   git fetch --tags && git rev-list -n 1 <tag>
   git branch -r --contains <tag>   # should include origin/master
   ```
3. Compute the SHA-256 yourself from the release asset. Do not copy a hash from the release notes, since those can be edited after the fact:
   ```bash
   gh release download <tag> -p notebooks-stripped.zip -O - | shasum -a 256
   ```
   Only `notebooks-stripped.zip` is used; `notebooks-full.zip` is not.
4. Share the tag and hash with the owning team via the internal process.
