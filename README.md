# Usage

`pip install revisitpy_server`

or

`uv add revisitypy_server`

```python
```

# Development

1. Pulling latest copy of the study repo
2. Changing env files to use "/" instead of "/study/"
3. `yarn run build`
4. Copy "dist" directory into "src/revisitpy_server"
5. Delete static directory
6. Rename dist to static
7. Update pyproject.toml with new version
8. build and push

## Publishing

Package major/minor versions follow ReVISit. Study release notifications must
include `client_payload.release_tag` (`vX.Y.Z`); the build uses that exact study
tag. By default, a new study series starts at `X.Y.0`; another publication in that series
increments the package patch independently. Each release records the full study
tag in `.study-release-tag` alongside the version and generated files. Subsequent runs
reject older study tags, including an older patch in the same series.

For a manual publication or an independent package patch, run
`new_version.yml` on `main` with
`study_tag` (for example, `v3.0.0`). An optional `release_version` selects an exact
new package version in the same major/minor series.

Publishing runs are serialized and push their version, lockfile, and bundled
assets before publishing. If `main` changes during the build, the push fails and
publication stops; start a new run from the updated branch.

A repeat study notification for the recorded tag skips building a new package.
If PyPI upload fails, use **Re-run failed jobs** on the original run while its
artifacts are available. The publish job reuses the saved wheel and source
distribution. It skips files whose SHA-256 matches the copy already on PyPI and
fails if an existing file differs.
