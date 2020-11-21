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

Now we have an array inside of and array and a color object inside the nested array. The goal is to put like colors in in similar arrays. We do this by averaging the red, blue, and green values from our array. every time a color is pushed we run an equation that tracks that array's average **rgb value**.

By designating a **tolerance**, we can decide how different we want our colors to be. The logic followed here is that a comparable color would be close in R, G, and B and therefore, we can check each new color object if it meets the array's computed averages. I have found that the only way to get a unique color is by setting the tolerance to something like 45. this means that your range of colors would be in the scope of 45 or whatever you decide set your tolerance to. If the tolerance is low you won't be able to run the algorithm properly for finding unique colors.

### Displaying Unique Colors

We should now have an array with several arrays of unique color groupings. Because we sorted each item by value, if we target the first item in each array, we will find our most recurring unique colors.

You can alternatively choose to display the average of each of these groups. You may remember that we used the averages in order to decide how our colors would be grouped. The averages I have seen are not very far off from the most recurring colors if not the same entirely. Some of the averages computed can often seem more inline with the image being processed as well.

### Model Example

```
clusteredColors = [
    [
        {
            value: 12324,
            rgb: "35, 23, 200",
            key: "35-23-200",
            red: 35,
            green: 23,
            blue: 200
        },
        {
            value: 925,
            rgb: "30, 33, 188",
            key: "30-33-188",
            red: 30,
            green: 33,
            blue: 188
        },
    ],
    [
        {
            value: 567,
            rgb: "125, 30, 0",
            key: "125-30-0",
            red: 125,
            green: 30,
            blue: 0
        },
        {
            value: 234,
            rgb: "137, 29, 5",
            key: "137-29-5",
            red: 137,
            green: 29,
            blue: 5
        }
    ]
]


