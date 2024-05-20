This is the data that is shared between all the Steps

Data in the shared object, may be set by by the browser, through the users interactions.
Or, data in the shared object may be set by the server, especially on first load of the page

```js
shared: {
    pointList: [ // the list of point Objects for the user to operate on, including the one they may have created.
            {   _id: ""
                subject: ""
                description: ""
                demInfo: {}
                groupedPoints: []
                parentId: "" // the mongoObj Id in string representation of the pointObj this relates to
            }
        ]
   

    groupedPointList: // the list of point Object, with groupedPoints added. Some points of pointList will be in this list, other points will be in groupedPoints of these points. 
    rankedPointList
    whys: {
        most
        least
    }
    rankings: {
        most:
        least:
    }
}
```
