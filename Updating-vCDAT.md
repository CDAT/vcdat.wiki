## Updating VCDAT

```
cd vcdat
git pull
./scripts/setup_mac.sh
cd frontend
npm install
```

## Updating VCS-Widgets

If you're `npm link`ed, you need to:

```
cd vcs-widgets
git pull
```

If you're not, `vcs-widgets` will be updated to the most recent package when you do `npm install` above.