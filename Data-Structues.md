This is the data that is shared between all the Steps

Data in the shared object, may be set by by the browser, through the users interactions.
Or, data in the shared object may be set by the server, especially on first load of the page

- initially the shared object will be {}
- the user may go forward and backwards though the steps, so components need to rerender and work with the new data if it changes.
- each "step" will try to get previous data through it's api call in case this isn't the first time the use has come through.
- each "step" will write it's data to the DB through it's api call as the user updates it.  The user should be able to come back to the same data.
- each "step" will call props.upsert({}) to write it's data to the shared object. Like: upsert({answerDoc: {_id: "1", subject: "the subject", ...}}) upsert will merge changes into the shared object.  The shared object will change, in order to trigger rerenders, but below that, only the properties that have changes will change.

- The dturn functions will be called immediately to
  1) insert the users statement
  2) getStatmentIds for the user to deliberate on.

- The other dturn functions won't be called until after the user has finished all the steps
  1) putGroupings
  2) rank

This is to allow the user to go forward and backward and return later - without effecting the dturn environment data until they are done.
getStatementIds will return the same statementIds everytime for the same round.

There's a little bit of a hole - where the user could change their statement, while or after other users have ranked and grouped it.
One recourse would be to prevent users from changing their initial statement, but lets wait and see how much of a problem that is.


```js
round: 1, // the round number (starting with 1) that the user is on.
completed: false, // if completed is true, the shared data can be view but not changed. Applies to this round, not others.
upsert: ()={}, // the function to call to add/change things in shared
shared: {
    demInfo: {}, // the data the user entered in the MoreDetails component- format depends on the jsonforms schema
    answerDoc: {}, // the user's answer
    myWhys: {
        most: [pointDoc, ... ], // one of these will be the one the users created in the answer step
        least: [pointDoc, ... ],
    },
    pointDocs: [ // the list of point Objects for the user to operate on, may include the one they may have created.
            {   _id: "",
                subject: "",
                description: "",
                demInfo: {},
                groupedPoints: [], // in round 1 this won't exist or will be empty. In subsequent rounds this may have pointDocs in it.
                parentId: "", // the mongo ObjectId in string representation of the pointObj this relates to
            }
        ],
    groupedPointDocs: [], // the list of pointDoc, with groupedPoints added. After the user's grouping step.  Some points of pointDocs will be in this list, other points will be in groupedPoints of these points.
    preRankings: [], // initial rankings or the pointDocs
    shownWhyPointDocs: { most: [], least:[]}, // the point docs gathered to show the user in pair compare. Note their parentIds will refer to the pointDoc they are why about.
    whyRankings: {most: [], least: []}, // rankings of the most and least 
    postRankings: [], // rankings of the pointDocs after the user has gone through the deliberation. 
}
```
