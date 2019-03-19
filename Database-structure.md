This is a guideline to replicate the database structure we will be using in our examples. 
Feel free to deviate from this model, but be aware that the Angular code will need to be adjusted to match.

To avoid any spelling errors, you can copy the names of the fields below.

**Restaurants** collection fields:

| Name          | Type    |
| ------------- |---------|
| name          | string  |
| description   | string  |
| averagePrice  | number  |
| freeDelivery  | boolean |
| imageUrl      | string  |
| michelinStars | number  |
| isAmerican    | boolean |

**Reviews** sub-collection fields:

| Name     | Type   |
| -------- |--------|
| content  | string |
| score    | number |
| username | string |

You can also find the data structures in the frontend code in the folder named interfaces