1. Follow the [Updating MIBs](https://github.com/netdisco/netdisco-mibs/wiki/Updating-MIBs) docs.
1. Configure git to help you release:

    * `git config --global push.followTags true` (push new tags together with commits)

1. If you are a registered developer, you can run the [Update OID Maps](https://github.com/netdisco/netdisco-mibs/actions/workflows/update_maps.yml) GitHub Action (will take about an hour), then `git pull`.
1. Edit the `VERSION` file and increment the version (e.g. `X.YYY`).
1. Commit this change:

    * `git add VERSION`
    * `git commit -m 'release X.YYY'`

1. Tag it:

    * `git tag -a X.YYY -m 'version X.YYY'`

1. Push to git:

    * `git push` (may need `--follow-tags` if you have an old version of git)

Done!

**It used to be that releases and uploading `netdisco-mibs.tar.gz` were manually done, but these are now GitHub Actions on this repo.**