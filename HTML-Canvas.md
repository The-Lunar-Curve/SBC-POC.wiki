Search By Color requires HTML Canvas in order to extract pixel data.

We followed the tutorial in this [link](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas) to get started.

### Setup

```var img = new Image();
img.crossOrigin = 'anonymous';
img.src = './link/to/image.jpg';

var canvas = document.getElementById('canvas');
var ctx = canvas.getContext('2d');

img.onload = function() {
    ctx.drawImage(img, 0, 0);
};

var original = function() {
    ctx.drawImage(img, 0, 0);
};
```

### The Loop

``` 
var imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
var pixelData = imageData.data;

for (var i = 0; i < pixelData.length; i += 4) {
     var red = pixelData[i];
     var green = pixelData[i + 1];
     var blue = pixelData[i + 2];
     var alpha = pixelData[i + 3];
 }
```


