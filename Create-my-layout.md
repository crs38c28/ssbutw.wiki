#### Folder
```
|
|-- ssbutw
    |-- dashboard
    |   |
    |   |-- Put Your Dashboard Here
    |   |-- my-dashboard.html
    |   `-- stream-control.html
    |-- graphics
    |   |
    |   |-- Put Your Layout Here
    |   `-- my-score-board-layout.html
    `-- package.json
```

#### add your page's info into `bundles/ssbutw/package.json`.
```
    "graphics": [
      {
        "file": "UMEBURA-light.html",
        "width": 1280,
        "height": 720,
        "singleInstance": false
      },
      ...
      {
        "file": "YourLayoutName.html",
        "width": 1920,
        "height": 1080,
        "singleInstance": false
      }
    ]
```