# Concept
During this course I created a datavisualisation with D3, my concept is that i'm going to show the most used materials throughout the collection. I'm going to do that with a sunburst diagram. Where the most inner circle describes the most basic materials from the thesaurus. And the outer circles describe more detailed versions of the thesaurus and their materials.

## Data
The data i'll be using is from a SparQL query. I manipulate it using a json format that D3 recognizes. It has a parent topic and children 'nodes'. The children are in an array
```json
{
  "name": "TOPICS",
  "children": [
    {
      "name": "Topic A",
      "count": 10,
      "children": [
        {
          "name": "Sub A1",
          "count": 4,
          "children": [
          ]
        },
        {
          "name": "Sub A2",
          "count": 4
        }
      ]
    },
    {
      "name": "Topic B",
      "children": [
        {
          "name": "Sub B1",
          "count": 3
        },
        {
          "name": "Sub B2",
          "count": 3
        },
        {
          "name": "Sub B3",
          "count": 3
        }
      ]
    },
    {
      "name": "Topic C",
      "children": [
        {
          "name": "Sub A1",
          "count": 4
        },
        {
          "name": "Sub A2",
          "count": 4
        }
      ]
    }
  ]
}

```

## Pictures of the concept
These are some pictures of how i wanted it to originally be, it shows a sunburst diagram. 

![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Concept%202_Tekengebied%201.png)

![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Concept%202_Tekengebied%201%20kopie.png)

## Pictures of how it looks now

### Version 1
This is how it looks like with the data rendered, its pretty standard, but also not completely correct. It gets the count of the sub categories wrong and cant quite fill them in.
![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Schermafbeelding%202019-11-13%20om%2016.20.13.png)

### Version 2
Because the count is wrong from the data i receive, i had to do something, instead i chose for a simpler form of showing the amount of categories. I just show what main category contains the most sub categories. That way it can completely fill it up. 
![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Schermafbeelding%202019-11-13%20om%2016.31.30.png)

This one is a more narrower search of the categories. That way you can easily see that there's a ton of different photo types.
![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Schermafbeelding%202019-11-13%20om%2016.31.52.png)

### Version 3
![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Schermafbeelding%202019-11-14%20om%2012.50.45.png)
![](https://github.com/kylebot0/functional-programming/blob/master/Github_images/Schermafbeelding%202019-11-14%20om%2014.21.57.png)