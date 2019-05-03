## Update playground

0. build owl (if not done)
1. `cp -r extras/playground/ dist/playground`
2. `git co gh-pages`
3. `cp dist/owl.js ./`
4. `rm -rf playground/`
5. `cp -r dist/playground ./`
6. commit changes, and push
