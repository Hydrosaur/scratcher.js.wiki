## index.html

    <!DOCTYPE html>
    <html>
    <head>
        <title>Scratch.js</title>
        <script type="text/javascript" src="/js/scratch.js"></script>
    </head>
    <body>
        <canvas id="canvas" style="border: 1px solid black"></canvas>
        <div id="images"></div>
    </body>
    </html>
## main.js

    Scratch.init(document.getElementById('canvas'));
    console.log(Scratch.game);