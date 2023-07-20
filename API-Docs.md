## Recipe Routes:

* GET /recipes
  * ``` 
      Recipes: [
           {
              id: 1,
              owner_id: 1,
              title: 'Chicken with Roasted Veggies',
              protein: 'Chicken',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com',
              images: [image.url, ....]
           }....
       ] 
     ``` 

* GET /recipes/my-recipes
  * recipes belong to logged in user
  * ```
 
      [
           {
              id: 1,
              owner_id: 1,
              title: 'Chicken with Roasted Veggies',
              protein: 'Chicken',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com',
              images: [image.url, ....]
           }....
       ] 
     ``` 
* GET /recipes/:recipe_id/images
  * images that belong to a recipe
  * ```
        [
           {id: 1, image_url: image.url, recipe_id: 1}, ....
        ]
    ```

* GET recipes/:recipe_id
  * ```
        {
              id: 1,
              title: 'Chicken with Roasted Veggies',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com'
              images: [image.url, ....],
              owner : [ 'Demo' ]
           }
    ```
 
* POST /recipes
  * ``` 
           {
              id: 1,
              title: 'Chicken with Roasted Veggies',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com'
           }
    ```

* PUT /recipes/:recipe_id
  * ``` 
           {
              id: 1,
              title: 'Chicken with Roasted Veggetables',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com'
           }
    ```
* POST /recipes/:recipe_id/images
  * ```
      {
         id: 1,
         image_url: 'image.url',
         recipe_id: 1
      }
    ```

* PUT /recipes/:recipe_id/images/:image_id
  * ```
      {
         id: 1,
         image_url: 'image.url',
         recipe_id: 1
      }
    ```

* DELETE /recipes/:recipe_id
  * ` { message: 'Successfully deleted' } `



## Comment Routes:

* GET /comments
  * ``` 
       Comments: [
          {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2,
          recipe_id: 1
           ]
          }, .....
        ] 
    ```
* GET /comments/:comment_id
  * ``` 
  
          {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2,
          recipe_id: 1
        }
    ```

* POST recipes/:recipe_id/comments
  * ```
         {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2,
          recipe_id: 1
          }
    ```
* PUT /comments/:comment_id
  * ```
         {
          id: 1,
          comment: 'I tried this recipe last night it was so good and my family loved it also!!'
          user_id: 2
          recipe_id: 1
          }
    ```
* DELETE /comments/:comment_id
  * ` { message: 'Successfully deleted' } ` 

## Favorites Routes:

* GET /favorites
  * ```
       Favorites: [
                 {
                   id: 1,
                   fave: True,
                   recipe_id: 1,
                   user_id: 1,
                   recipe: [{.... recipe details}],
                   ownerL [ 'Demo' ]
                 }
              ]
    ```
* POST recipes/:id/favorites
  * ```
         {
            id: 1,
            fave: True,
            recipe_id: 1,
            user_id: 1
          }
    ```
* DELETE /favorites/:id
  * ` { message: 'Successfully removed like' } `
* Not sure if it is necessary:
  * PUT /likes/:id

## Rating Routes:

* GET /ratings
  * ``` 
       Ratings: [
          {
          id: 1,
          rating: 4.5,
          user_id: 2,
          recipe_id: 1,
          }, .....
        ] 
    ```
* POST recipes/:id/ratings
  * ```
         {
          id: 1,
          rating: 4.5,
          user_id: 2,
          recipe_id: 1,
          }
    ```
* PUT /ratings/:id
  * ```
         {
          id: 1,
          rating: 3.4,
          user_id: 2,
          recipe_id: 1,
          }
    ```
* DELETE /ratings/:id
  * ` { message: 'Successfully deleted' } ` 
