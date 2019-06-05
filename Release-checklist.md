# Releasing Owl

## Updating Owl 

1. run `npm run test` to make sure everything is ok!
2. create release commit in master:
   - upgrade version in `package.json`  
   - upgrade links in `readme.md`
   - commit message: `[REL] bump to vX.Y.Z`
3. `npm run build`, `npm run minify`
4. create draft release on github. add notes, add files `owl.js` and `owl.min.js`
5. push on master
6. publish github draft release (this creates git tag)
7. [update github page](#Updating-Owl-Github-Page)
8. add new code to benchmarks
   - duplicate last `owl-x.y.z`
   - `cp dist/owl.js extras/benchmarks/owl-0.12.0/`
   - edit new `extras/benchmarks/owl-.../index.html` to update reference to version in title
   - exit `extras/index.html` to add reference to new benchmarks 

## Updating Owl github page

0. build owl (if not done)
1. `cp -r extras/playground/ dist/playground`
2. `git co gh-pages`
3. `cp dist/owl.js ./`
4. `rm -rf playground/`
5. `mv dist/playground ./`
6. commit changes (message: `[IMP] owl: update to vX.Y.Z`), and push
