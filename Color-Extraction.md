### Group Pixels 

group by how many times they appear on an image

``` 
for (var i = 0; i < pixels.length; i += 4) {
    var color = `${pixels[i]}-${pixels[i + 1]}-${pixels[i + 2]}`;
    if (newColors[color]) {
        newColors[color].value++
    } else {
        newColors[color] = {
            value: 1,
            rgb: `${pixels[i]}, ${pixels[i + 1]}, ${pixels[i + 2]}`,
            key: color,
            red: pixels[i],
            green: pixels[i+1],
            blue: pixels[i+2]
        }
    }
}
```

### Sort The New Array

in this example we are using orderBy from lodash

`orderBy(colors, 'value', 'desc');`

### Clustering

Using the k-means algorithm we will follow the steps below.

Create a new array `let clusteredColors = [];`

Push your first color to the new array inside of it's own array clusteredColors.push([newColorObject]);


