Search By Color requires HTML Canvas in order to extract pixel data.

We followed the tutorial in this [link](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas) to get started.

`var img = new Image();`
`img.crossOrigin = 'anonymous';`
`img.src = './assets/rhino.jpg';`

`var canvas = document.getElementById('canvas');`
`var ctx = canvas.getContext('2d');`

`img.onload = function() {`
    `ctx.drawImage(img, 0, 0);`
`};`

`var original = function() {`
    `ctx.drawImage(img, 0, 0);`
`};`

