Before attempting these first steps, follow these [instructions](https://github.com/firestoreworkshop/frontend/wiki/What-to-do-before-attending-the-workshop).

# Firebase Console

1. Open [firebase.google.com/](https://firebase.google.com/)

2. Click 'Go to console' in the top right

3. Create a project with a cool and unique name

4. Open it

5. In the Firebase console, go to database. Then create the Firestore database in test mode.

6. Navigate to cloud Firestore /| create new collection named "restaurants" (NB you can't change the name after is created, check your spelling)

7. Add a few documents (restaurants) with give them a "name" field and a cool name, as well as a description.
See this [link](https://github.com/firestoreworkshop/frontend/wiki/Database-structure) for the final database structure.


-------------

# The Frontend

Clone or download the code

Open in your favorite editor (reccomen VSCODE)

Open folder in terminal and:
1. `npm install`
2. `npm run start`
3. Open localhost:4200 in the browser of your choice (we recommend IE6)

### In Firebase
Under the project overview (frontpage of console), click on the 'Add an app to get started' for web Copy the content between var config = { and } Paste that into your src/environment/environment.ts file after firebase: {

### Get and display data
In home.component.ts, add this to the function named updateQuery():
```    
this.restaurants = this.firestore.collection<Restaurant>(
      'restaurants',
      (reference => reference)
).snapshotChanges().pipe(map(stream => this.mapStream(stream)));
```