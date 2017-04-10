## index.html

    <!DOCTYPE html>
    <html>
    <head>
        <title>Scratch.js</title>
        <script type="text/javascript" src="js/scratch.js"></script>
    </head>
    <body>
        <canvas id="canvas" width="640" height="480" style="border: 1px solid black"></canvas>
    </body>
    </html>
## main.js

    Scratch.init(document.getElementById('canvas'));
    Scratch.importImage("char", "http://gregfranko.com/images/JavaScript-logo-small.png");
    Scratch.loadImages(start);


    function start() {
	    var sprite1 = new Sprite("char");
	    sprite1.goto(-50, -50);
	    sprite1.draw();
	    console.log(Scratch.game);
    }