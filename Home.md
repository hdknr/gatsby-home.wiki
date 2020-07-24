Welcome to the gatsby-home wiki!

## node

~~~zsh
% node -v
v14.5.0
~~~

## Install

- install [gatsby-cli](https://www.npmjs.com/package/gatsby-cli)

~~~zsh
% npm install -g gatsby-cli
npm WARN deprecated core-js@2.6.11: core-js@<3 is no longer maintained and not recommended for usage due to the number of issues. Please, upgrade your dependencies to the actual version of core-js@3.
/Users/hdknr/.anyenv/envs/nodenv/versions/14.5.0/bin/gatsby -> /Users/hdknr/.anyenv/envs/nodenv/versions/14.5.0/lib/node_modules/gatsby-cli/cli.js

> gatsby-telemetry@1.3.22 postinstall /Users/hdknr/.anyenv/envs/nodenv/versions/14.5.0/lib/node_modules/gatsby-cli/node_modules/gatsby-telemetry
> node src/postinstall.js || true


> gatsby-cli@2.12.65 postinstall /Users/hdknr/.anyenv/envs/nodenv/versions/14.5.0/lib/node_modules/gatsby-cli
> node scripts/postinstall.js

Success!

Welcome to the Gatsby CLI! Please visit https://www.gatsbyjs.org/docs/gatsby-cli/ for more information.

npm WARN acorn-dynamic-import@4.0.0 requires a peer of acorn@^6.0.0 but none is installed. You must install peer dependencies yourself.

+ gatsby-cli@2.12.65
updated 19 packages in 21.314s
~~~

## Start

~~~zsh
% npx gatsby new gatsby-home https://github.com/gatsbyjs/gatsby-starter-hello-world
info Creating new site from git: https://github.com/gatsbyjs/gatsby-starter-hello-world.git
Cloning into 'gatsby-home'...
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 16 (delta 0), reused 9 (delta 0), pack-reused 0
Unpacking objects: 100% (16/16), 360.79 KiB | 658.00 KiB/s, done.
success Created starter directory layout
info Installing packages...
✔ Which package manager would you like to use ? › npm
info Preferred package manager set to "npm"

> fsevents@1.2.13 install /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/node_modules/fsevents
> node install.js

  SOLINK_MODULE(target) Release/.node
  CXX(target) Release/obj.target/fse/fsevents.o
  SOLINK_MODULE(target) Release/fse.node

> core-js@2.6.11 postinstall /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js on Open Collective or Patreon: 
> https://opencollective.com/core-js 
> https://www.patreon.com/zloirock 

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)


> core-js-pure@3.6.5 postinstall /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/node_modules/core-js-pure
> node -e "try{require('./postinstall')}catch(e){}"


> gatsby-telemetry@1.3.14 postinstall /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/node_modules/gatsby-telemetry
> node src/postinstall.js || true


> gatsby-cli@2.12.52 postinstall /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/node_modules/gatsby/node_modules/gatsby-cli
> node scripts/postinstall.js


> gatsby@2.23.12 postinstall /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/node_modules/gatsby
> node scripts/postinstall.js

added 1885 packages from 988 contributors and audited 1887 packages in 23.515s

134 packages are looking for funding
  run `npm fund` for details

found 651 low severity vulnerabilities
  run `npm audit fix` to fix them, or `npm audit` for details
info Initialising git in gatsby-home
Initialized empty Git repository in /Users/hdknr/Documents/Dropbox/Projects/sample/gatsby-home/.git/
info Create initial git commit in gatsby-home
info
Your new Gatsby site has been successfully bootstrapped. Start developing it by running:

  cd gatsby-home
  gatsby develop
~~~
