### How to compile

### Debian/Ubuntu way

Easiest way would be using apt package manager.Alternate source offer recent version of Node.js PPA which is maintain by Chris Lea.

optional: `sudo add-apt-repository ppa:chris-lea/node.js` 

First, install node.js

1. Install the package`sudo apt-get update && sudo apt-get install nodejs npm -y`

2. Make a symlink for `node` command. `sudo ln -s "$(which nodejs)" /usr/bin/node`

3. Verify nodejs and npm installation.

Second, install `tsc` (the TypeScript compiler)

4. `sudo npm install -g typescript`

Go to the directory and compile source:

    tsc ./src/battleModel.ts --out compiled.js --removeComments --target ES5

### How to run the simulation mode locally

##### Chrome

Close all running chrome instances first. Then start Chrome executable with a command line flag:

    chrome --allow-file-access-from-files

On Windows, the easiest is probably to create a special shortcut which has added flag (right-click on shortcut -> properties -> target).

##### Firefox

Go to `about:config`

Find `security.fileuri.strict_origin_policy` parameter

Set it to `false`