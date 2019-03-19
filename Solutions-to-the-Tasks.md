Here you can find a solution to the tasks in the Workshop. It is possible to solve it in many different ways, and the ones below are just a suggestion. 

# Task 1
[The first streps](https://github.com/firestoreworkshop/frontend/wiki/The-first-steps-of-the-workshop)

# Task 2
[The first streps](https://github.com/firestoreworkshop/frontend/wiki/The-first-steps-of-the-workshop)

Here is the data structure:
[Data structure in Firestore](https://github.com/firestoreworkshop/frontend/wiki/Database-structure)

# Task 3
[The first streps](https://github.com/firestoreworkshop/frontend/wiki/The-first-steps-of-the-workshop)

# Task 4
In ` home.component.ts`:
```
updateQuery() {
    this.restaurants = this.firestore.collection<Restaurant>(
      'restaurants',
      (reference => reference.where('freeDelivery', '==', true).where('averagePrice', '<', 500))
    ).snapshotChanges().pipe(map(stream => this.mapStream(stream)));
  }
```

### Bonus of adding orderBy
In ` home.component.ts`:
```
  updateQuery() {
    this.restaurants = this.firestore.collection<Restaurant>(
      'restaurants',
      (reference => reference.where('freeDelivery', '==', true).where('averagePrice', '<', 500).orderBy('averagePrice'))
    ).snapshotChanges().pipe(map(stream => this.mapStream(stream)));
  }
```

# Task 4.5
In ` home.component.ts`:
```  
createQuery(reference: Query) {
    if (!this.searchEnabled) {
      return reference = reference.orderBy('averagePrice', 'asc');
    }

    if (this.freeDelivery) {
      reference = reference.where('freeDelivery', '==', this.freeDelivery);
    }
    if (this.isAmerican) {
      reference = reference.where('isAmerican', '==', this.isAmerican);
    }
    reference = reference
      .where('averagePrice', '>=', this.minPrice)
      .where('averagePrice', '<=', this.maxPrice)
      .orderBy('averagePrice', 'asc');
    return reference;
  }

  updateQuery() {
    this.restaurants = this.firestore.collection<Restaurant>(
      'restaurants',
      (reference => this.createQuery(reference))
    ).snapshotChanges().pipe(map(stream => this.mapStream(stream)));
  }
```

# Task 5
Go to the file `restaurant.component.ts`
```
  loadRestaurant() {
    this.restaurant = this.firestore.collection<Restaurant>(
      'restaurants'
    ).doc<Restaurant>(this.id).valueChanges();
  }
```

# Task 6
### Show comments
In `reviews.component.ts`
```
  ngOnInit() {
    this.reviews = this.firestore.collection<Restaurant>(
      'restaurants'
    ).doc<Restaurant>(this.id).collection<Review>('reviews').valueChanges();
  }
```

### Add Comments
[Comments data structure](https://github.com/firestoreworkshop/frontend/wiki/Database-structure)

In `add-review.component.ts`
```
  addReview() {
    this.firestore.collection<Restaurant>(
      'restaurants'
    ).doc<Restaurant>(this.data.id).collection<Review>('reviews').add({
      score: this.score,
      username: this.username,
      content: this.content
    }).then(() => {
      this.dialogRef.close();
    });
  }
```

# Task 7
[Publish tutorial](https://github.com/firestoreworkshop/frontend/wiki/Publish-webpage-to-firebase)

# Task ∞
[Answer](https://i.imgur.com/XOBpGNB.gif?noredirect)
