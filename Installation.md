### First You Need
- [git](https://git-scm.com/)
- [node.js+npm](https://nodejs.org/en/download/)

### Install NodeCG (from nodecg-cli)
```
npm install -g nodecg-cli bower
mkdir your-nodecg-project-name
cd your-nodecg-project-name
nodecg setup
```

### Build from Dev Bundle (If you want to modify my dashboard/default layout)
![dev](https://i.imgur.com/dnvoCRD.png)
1. Install NodeCG (you can use [nodecg-cli](https://www.npmjs.com/package/nodecg-cli))
2. Download [dev bundle](https://github.com/crs38c28/ssbutw/archive/master.zip) and extract to `nodecg/bundles/ssbutw-dev`
3. Create [Configuration file](https://nodecg.com/tutorial-6_nodecg-configuration.html) at `nodecg/cfg/nodecg.json` and put `"ssbutw"`(bundle name) in `"bundles"`-> `"enabled"`.
4. cd to `nodecg/bundles/ssbutw-dev`, run `npm install`
5. a) if you want to develop, run `npm run watch`
6. b) build the bundle, run `npm run build`
7. It will create a folder at `nodecg/bundles/ssbutw`, which is the final bundle
8. cd to `nodecg/bundles/ssbutw`, run `npm install` (this is used for the 'extension')
9. start using nodecg `nodecg start`

### Directly Download Build Bundle (If you want to add your own dashboard/layout)
![build](https://i.imgur.com/C84ldTh.png)
1. Install NodeCG (you can use [nodecg-cli](https://www.npmjs.com/package/nodecg-cli))
2. Download [bundle](https://github.com/crs38c28/ssbutw/archive/bundle.zip) and extract to `nodecg/bundles/ssbutw`
3. cd to `nodecg/bundles/ssbutw`, run `npm install` (this is used for the 'extension')
4. add your layout to `nodecg/bundles/ssbutw/graphics`
5. add page's info into `bundles/ssbutw/package.json`
6. start using nodecg `nodecg start`
