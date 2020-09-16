### Overview
Azure Functions (similar to an AWS Lambda) allow you to run small bits of code or functions without having to worry about servers, infrastructure, or the boilerplate code of an entire Rails/Django/backend app. Because of this, we’re leaning towards using Azure Functions for the Mapping Viz project because the app doesn’t require any POST requests or auth, and we only have a handful of tables we’re worried about.    

I’ve started diving into Azure Functions to get a POC working in Javascript; however, you can also write Azure Functions in C#, Python, or a couple other languages. There’s a great quick start guide available [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code?pivots=programming-language-javascript). One plus I've noticed from an Azure Function is that you can get a function app working with a quick VS Code plugin or CLI command.

### What kind of database?
After getting a Function up and running with the VS Code plugin, I first need to get the function chatting with a local database. I'm working with PostgreSQL, because that's how our Panoptes databases are stored. We also have the luxury of adding extra databases to our already existing, multi-tenant Postgres server instances, `zooniverse-production` and `zooniverse-staging`. A lot of [docs](https://docs.microsoft.com/en-us/azure/azure-functions/functions-scenario-database-table-cleanup) on Azure Functions mention connecting to an Azure SQL server, but there's no reason you can't connect to a PostgreSQL database, or a local database for that matter, to get things working.

### What is my use case?
For starters, what is this app trying to do? There are two bits of information we're trying to pluck from a database for the Mapping Viz Tools app. 

1. **Return information from a `Subjects` table giving all of the subjects within a given bounds:**  
    The Mapping Viz Tools frontend allows a user to draw a green rectangle over a map location in the Falklands. Once drawn, that rectangle will have geographic bounds, including a minimum and maximum latitude as well as a minimum and maximum longitude. After doing so, the database should be pinged and return all subjects within those rectangle bounds. A sample query for this might look like:  `SELECT * FROM subjects where lat < ${maxLat} and lat > ${minLat}
        and lon < ${maxLon} and lon > ${minLon}`;  

    Running the query above should return all of the subjects within a bounds for the Subjects table. Those frontend will take those subjects from the backend and display them on the sub-map shown from the rectangle the user drew. This may be in the form of visual markers, points, that UI element is still TBD.

2. **Return information from the `SST`(Temperature) table to display on the charts:**  
    TBA as we figure out the best way to optimize these queries and structure these tables.

### How can I do this in Javascript? 
As mentioned earlier, Azure Functions can be written in multiple languages, I simply chose Javascript given my familiarity with the language. There's a great [sample repo](https://github.com/Azure-Samples/azure-sql-db-node-rest-api) I examined for references as well as a [blog](https://devblogs.microsoft.com/azure-sql/rest-api-with-azure-functions-javascript-and-azuresql/) article I found helpful.

One thing of note, both of those links above mention using [Tedious](https://github.com/tediousjs/tedious) to connect the Node app to a SQL database, and we're more concerned with PostgreSQL. Because of that, I'm using the `pg` [package](https://github.com/brianc/node-postgres/tree/master/packages/pg) instead to handle my database connections. 

A **very** contrived example looks like this:  

```
const pg = require('pg');

function executeSQL(context, params) {
    const connectionString = 'postgres://postgres:postgres@localhost:5432/sample_db'
    const client = new pg.Client({ connectionString })
    let result = '' 

    client.connect();
    const { maxLat, minLat, maxLon, minLon } = params

    const query = `SELECT * FROM subjects where lat < ${maxLat} and lat > ${minLat}
        and lon < ${maxLon} and lon > ${minLon}`;

    client.query(query).then(res => {
        context.res = {
            body: res.rows
        } 
        context.done()  
    })
}

// Entry point for the function. Note async is removed here
module.exports = function (context, req) {
    executeSQL(context, req.query)
}
```

Running the function above should return a result if I hit the endpoint `http://localhost:7071/api/subjects?maxLat=-52&minLat=-52.1&minLon=-58.5&maxLon=-58.4` when the Function is running (`fn + F5` from VS Code), as long as I have a local PostgreSQL server running with a `subjects` table and valid data. This also assumes the folder containing your function's `index.js` file is titled 'Subjects' (see route).

Again, this is still a WIP. The above example only logs out the results. This example still needs to account for error handling and managing the connection (`context.done()`?).