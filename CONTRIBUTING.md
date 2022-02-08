### Bump version

Make sure all your changes are committed.

The following commands should only ever be ran from the most up-to-date `main` branch.

```bash
git checkout main
git fetch origin
git pull origin main
```

Run:

```bash
npm run bumpversion-{major | minor | patch}
git push
git push --tags
```