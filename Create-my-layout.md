#### Start NodeCG
```
nodecg start
```
You need NodeCG to get 'Replicant' value.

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

#### Add your page's info into `bundles/ssbutw/package.json`.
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

### [Example] Simple Scoreboard
```html
<!DOCTYPE html>
<html>
<body>
  <div id="event"></div>
  <div id="player1name"></div>
  <div id="player1score"></div>
  <div id="player1twitter"></div>
  <div id="player1country"></div>
  <div id="player2name"></div>
  <div id="player2score"></div>
  <div id="player2twitter"></div>
  <div id="player2country"></div>
  <script>
    var tournament;
    nodecg.Replicant('tournament').on('change', (newValue, oldValue) => {
      // update tournament value here
      tournament = newValue;
      document.getElementById('event').innerText = tournament.event;
      document.getElementById('player1name').innerText = tournament.player[0].displayName;
      document.getElementById('player2name').innerText = tournament.player[1].displayName;
      document.getElementById('player1score').innerText = tournament.player[0].score;
      document.getElementById('player2score').innerText = tournament.player[1].score;
      document.getElementById('player1twitter').innerText = tournament.player[0].twitter;
      document.getElementById('player2twitter').innerText = tournament.player[1].twitter;
      document.getElementById('player1country').innerText = tournament.player[0].country;
      document.getElementById('player2country').innerText = tournament.player[1].country;
    });
  </script>
</body>
</html>
```
Now you can try to change score/name in the scoreboard.

![Result](https://i.imgur.com/EGS4oN4.png)

### Animation

[GSAP](https://greensock.com/gsap)  
You can use 'GSAP TweenMax/TimeLineMax' to do animation.
