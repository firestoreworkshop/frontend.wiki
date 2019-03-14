Open firebase.com

Click 'Go to console' in the top right

Create a project with a cool and unique name

Open it

Under the project overview, click on the 'Add an app to get started' for web
Copy the content between var config = { and }
Paste that into your src/environment/environment.ts file after firebase: {


Back in the Firebase console, go to database. Then create the Firestore database in test mode.

Navigate to cloud Firestore /| create new collection named "restaurants" (NB you can't change the name after is created, check your spelling)

Add a few documents (restaurants) with give them a "name" field and a cool name, as well as a description.
See this [link](https://github.com/firestoreworkshop/frontend/wiki/Database-structure) for the final database structure.


-------------

# The Frontend

In home.component.ts, add this to the function named updateQuery():
```    
this.restaurants = this.firestore.collection<Restaurant>(
      'restaurants',
      (reference => reference)
).snapshotChanges().pipe(map(stream => this.mapStream(stream)));
```