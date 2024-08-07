This is the data that is shared between all the Steps

Data in the shared object, may be set by by the browser, through the users interactions.
Or, data in the shared object may be set by the server, especially on first load of the page

```js
shared: {
    demInfo: {}, // the data the user entered- format depends on the jsonforms schema
    answerDoc: {}, // the user's answer
    pointDocs: [ // the list of point Objects for the user to operate on, may include the one they may have created.
            {   _id: ""
                subject: ""
                description: ""
                demInfo: {}
                groupedPoints: []
                parentId: "" // the mongoObj Id in string representation of the pointObj this relates to
            }
        ]
    groupedPointList: // the list of pointDoc, with groupedPoints added. Some points of pointList will be in this list, other points will be in groupedPoints of these points. 
    preRankDocs: {
        most: [doc,...], least: [doc,...]} 

    postRankedDocs:
        most: [doc,...], least: [doc,...]} 

    rankedPointList: {
    myWhys: {
        most: [pointDoc, ... ]
        least: [pointDoc, ... ]
    }
    shownWhas: { most: [], least: []},
    whyRankings: {
        most: 
        least:
    }
}
```
