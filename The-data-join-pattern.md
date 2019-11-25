# Data from bar to donut
In this example, I'll explain how I connect two different charts. The first chart is a horizontal bar chart which, in this case, updates the data of the donut chart. You can see the bar chart as a fancy alternative to a dropdown. Once the user hovers over a bar in the graph, the content will update. 

### The process
1. Get the right data with selection of the bar chart
2. Pass the data to an update function
3. Update the donut chart

> Disclaimer this explanation is a simplified version of the prototype.

![Image from Gyazo](https://i.gyazo.com/5501ba6a35d6204a87395a91632bd03c.gif)

## What data do we update here?
There are 19 main categories in total, but for this example, I'll show 2. This is how the objects are structured. In this case, we want to populate the donut chart with materials from the first category and then update it with materials from the second.

``` js
0: {name: "communicatie", value: 557474, materials: Array(5)}
1: {name: "kunst", value: 188227, materials: Array(5)}
```

Each category shows the 5 most common materials. The materials have a name(string) and value(number) which is the number of objects of said material. 

``` js
0: {name: "papier (vezelproduct)", value: 12411}
1: {name: "papier (vezelproduct)", value: 7792}
2: {name: "inkt", value: 7473}
3: {name: "houtsnede (drukprocedé)", value: 6640}
4: {name: "pigment", value: 6378}
```

``` js
0: {name: "katoen", value: 5059}
1: {name: "katoen", value: 4641}
2: {name: "weefprocedés en -technieken (textiel)", value: 2541}
3: {name: "weefprocedés en -technieken (textiel)", value: 2133}
4: {name: "katoen", value: 2074}
```

## How to update the data?
Retrieving the data is fairly simple. What we do, is first update the donut graph with the data of the first category. To get this then we look at `categories[0]`. 

Then we need to update this to the current category. With events like `mouseenter` you can get the current index of the element you are hovering on. Make sure you pass two arguments. The first one is for the element itself, the second will be your index.

``` js
.on('mouseenter', function(d, selectedBar) {
  console.log('current index:', selectedBar);
  console.log('current data:', categories[selectedBar]);
  ...
});
```

![Image from Gyazo](https://i.gyazo.com/bdbb118e3ec1844c67d9c9e7eb05870b.gif)

## Pass data to the update function
This data will be passed to the update function. This is done inside the event described above. 

``` js
updateDonutChart(categories[selectedBar]);
```


## Updating the Donut Graph
This is the update function to which we pass the new data. 
- Creates the paths(slices) of the donut
- Identifies(enter) any DOM elements that need to be added array is longer than the selection
- Animate the new paths
- Clears data and DOM elements 

``` js
function updateDonutChart(data) {
  // update, bind data to DOM elements
  const slice = donutContainer
    .select('.slices')
    .selectAll('path.slice')
    .data(pie(data))

  // enter
  slice
    .enter()
    .insert('path')
    .style('fill', (d, i) => color[i])
    .attr('class', 'slice');

  // animate
  slice
    .transition()
    .duration(500)

  // remove
  slice.exit().remove();
}
```



https://www.youtube.com/watch?v=IyIAR65G-GQ


when you call select all and then dot data that's when you create a d3 data join the data join of d3 concerns itself with data and array of data and elements as in Dom elements for example our circle elements and it's able to handle these three cases of enter update and exit.

![](https://www.amphinicy.com/sites/default/files/inline-images/D3-2.png)

- exit in this case remove the data, but keeps the DOM element
- You can modify this element if you want
- with remove you can remove the dom element as wells



Het moet duidelijk zijn hoe enter, update exit gebruikt wordt. Wordt bijv de vis aangepast van cirkels dan is dat niet zo goed als wanneer cirkels worden verwijderd via de loop. (edited)


# Updating the donut chart

# Updating the bar chart

``` js
 .on('mouseover', function(d, i) {
      handleDonutHover(d, i, categories, data, xScale);
      d3.select('.donut-title').text(`${d.data.value}`);
      d3.select('.donut-sub-title').text('Objecten');
      d3.select(this)
        .style('cursor', 'pointer')
        .style('fill', shadeColor(color[i], -20));
    })
    .on('mouseout', function(d, i) {
      handleDonutLeave(categories, xScale);
      d3.select(this)
        .style('cursor', 'none')
        .style('fill', color[i]);
    })
```


``` js

function handleDonutHover(d, i, categories, data, xScale) {


  d3.select('.bar-chart h1').text(capitalize(data[i].name));
  d3.select('.bar-chart p').text('Welke categorieën hebben dit material?');
  d3.selectAll('.bar').attr('width', (d, j) => {
    // check if there if the value exists then get that value with filter
    const hasMaterial = categoriesWithClickedMaterial[j];
    const material = categories[j].materials.filter(el => el.name === data[i].name);
    return hasMaterial ? xScale(material[0].value) : 0;
  });
}

```



```
  // returns an arry with true or false if it contains the clicked material
  const categoriesWithClickedMaterial = categories.map(el => {
    return el.materials.some(function(subElement) {
      return subElement.name === data[i].name ? el : false;
    });
  });
```

