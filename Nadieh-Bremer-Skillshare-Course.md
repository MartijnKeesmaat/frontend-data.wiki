During the weekly checkup [Danny](https://github.com/dandevri) pointed me to the skillshare course of [Nadieh Bremer](https://www.skillshare.com/profile/Nadieh-Bremer/2481549). In her course, Nadieh talks about the concepts she uses to create graphs. It's her goal to show interesting and visually pleasing visualizations. She goes beyond the basics and creates something unique. In my current design, I implemented the techniques she described in her course. An example of this is combining the brusher from a timeline graph with a horizontal bar chart.

# #1 Combining charts

- When you have a lot of variables
- 5, 6 or 7 variable

![Untitled-b4d1af5f-fc4a-4354-a597-23d92c8b3237](https://user-images.githubusercontent.com/8048514/68546064-417e4b00-03d3-11ea-858f-045d39977624.png)

- Take the basic components of charts and combine them
- For example this connected scatted plot
- Scatter plot
- Timeline

![Untitled-eab1e77c-ee2d-48c4-a0e8-afc10012a86b](https://user-images.githubusercontent.com/8048514/68546068-4216e180-03d3-11ea-8eb9-81878e10c9b7.png)

- Beeswarm
  - Histogram
  - network chart

![Untitled-b5bf6642-8744-4bbd-b3c6-c663dcfea1e7](https://user-images.githubusercontent.com/8048514/68546065-417e4b00-03d3-11ea-90e5-ca7c786398e0.png)

- Circle packing
- Added bar charts in each circle
  - Click to zoom

![Untitled-03093e9e-6db6-48f6-b0b6-d9d82467d761](https://user-images.githubusercontent.com/8048514/68546057-40e5b480-03d3-11ea-877f-73b28d075d1a.png)

- Multiple graphs into an union shape
- Usually have one thing in common, usually it's time

![](Untitled-86123012-33be-4a9e-b66e-09f05f7d78e0.png)

- another example

![Untitled-86123012-33be-4a9e-b66e-09f05f7d78e0](https://user-images.githubusercontent.com/8048514/68546061-40e5b480-03d3-11ea-9dd7-bd713f82ce88.png)
![](Untitled-a470a5b7-8411-4c40-b037-19ec61ea6918.png)
![Untitled-48755df5-4f3a-4fcb-8d88-7c2ae78fb7c6](https://user-images.githubusercontent.com/8048514/68546058-40e5b480-03d3-11ea-8092-37999f9d360a.png)

- example without time

- Combine the UI
- Timeline uses the brush, element below which shows a partial view of the chart which can be scrolled

![Untitled-c27507f3-4489-4146-a380-60035a1a6e3b](https://user-images.githubusercontent.com/8048514/68546067-4216e180-03d3-11ea-9d43-6cdcceeead9e.png)

![Untitled-56b83dfc-c1b6-41b1-b5da-72c1014d7eca](https://user-images.githubusercontent.com/8048514/68546055-40e5b480-03d3-11ea-88a4-d20b5bad2c90.png)

- She used that here for bar charts
  [The Data Visualisation Catalogue](https://datavizcatalogue.com/)

- You can use [this site](https://datavizcatalogue.com/) for inspiration to combine

# #2 Reusing charts

- She uses [Pinterest](https://nl.pinterest.com/nadiehbremer/) to collect interesting charts
- Reusing is more advanced than combining
- You need more knowledge about each chart
- This went naturally because she sketches all her charts first
- It's conceptually more advanced, not creating them (it's more difficult to come up with them)

# #3 Designing charts

- Visual elements
  - Fonts
  - Colours
  - Layout
- Usually the defaults are not that good
- Don't trust the defaults
- Remove grid lines if they are not needed
- Mute the axes if they are not the most important and highlight the actual data
- Try out different colour palettes, they have real meaning with charts
- She usually starts out with a rainbow because it's fun
- Then look at layout
- Where do you place the legend, data, axes
- Hierarchy of charts
  1. Data
  2. Title
  3. Grid lines
  4. Legend
  5. Extra annotation
- West left to right, top to bottom
- Then look at effects
- A simple effect is the blend modes

  ![](<![Untitled-649ec86e-8eca-45dc-9411-cd8c974e00fa](https://user-images.githubusercontent.com/8048514/68546056-40e5b480-03d3-11ea-9441-e07b26159678.png)>)
  [Color blending - Infinity showcase](http://bl.ocks.org/nbremer/cbf61944aeb3204d3e4986ea645afc2b)

  - She uses multiply and screen (whiter and darker)
  - Use this when you have overlap in charts
  - If something is on top it's not fair for the one below

- Use gradient to make them more interesting
- Or a gooey effect
- Or motion blur to symbolise flow
- Animated gradient to highlight flow
- Place legend, and extra info as close to the data

![Untitled-11186992-8aeb-4cac-928f-5771110cdc51](https://user-images.githubusercontent.com/8048514/68546060-40e5b480-03d3-11ea-97e1-eb39f973a9e4.png)

- Like here, labels are next to each

# #4 Hacking visualisations

- Most advanced level of going beyond the basics
- There is often something close to what you want. So start from their and hack until you got your results

![Untitled-1bf5f656-c361-42f4-8f63-b0e4b5fe79db](https://user-images.githubusercontent.com/8048514/68546054-404d1e00-03d3-11ea-8bc4-b8627d5faa95.png)

![Untitled-205724f0-3467-4567-b790-18d45a76c914](https://user-images.githubusercontent.com/8048514/68546059-40e5b480-03d3-11ea-94b1-5c167d7ce923.png)

- She makes really cool sketches
- Which makes presenting the process more clear and interesting
- Hacking away is starting with the work from someone else, changing the source code and making it your own
- She recommends D3 for this since you have the most freedom with it, you are less constraint by the tool

# #5 Tips for gathering data

- Pick a topic that truly interests you (LOTR for her)

1. Google a topic with data or dataset
   - They are usually hidden in a Github repo or blog or excel sheet
2. Scrape data from websites when data is structured (IMDB works well for this)
   - There are tools for this you can use by dragging and dropping
3. Use API's
   - Combine, she scraped books from Amazon and combined that with the goodreads API
4. Ask others
5. Create manually
