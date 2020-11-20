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



