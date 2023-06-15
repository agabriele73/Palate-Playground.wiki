Recipe Routes:

* GET /recipes
  * ``` Recipes: [
           {
              id: 1,
              owner_id: 1,
              title: 'Chicken with Roasted Veggies',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com'
              images: [image.url, ....]
           }....
       ] ```  
* POST /recipes
  * ``` 
           {
              title: 'Chicken with Roasted Veggies',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com'
              images: [image.url, ....]
           }
    ```
* PUT /recipes/:id
  * ``` 
           {
              title: 'Chicken with Roasted Veggetables',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com'
              images: [image.url, ....]
           }
    ```
* DELETE /recipes/:id
  * ` { message: 'Successfully deleted' } `

Comment Routes:

* GET /comments
  * ``` Comments [
          {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2
          }, .....
        ] ```
* POST /comments
  * ```
         {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2
          }
    ```
* PUT /comments/:id
  * ```
         {
          id: 1,
          comment: 'I tried this recipe last night it was so good and my family loved it also!!'
          user_id: 2
          }
    ```
* DELETE /comments/:id
  * ` { message: 'Successfully deleted' } ` 

BookMark routes:

* GET /bookmarks
* POST /bookmarks
* PUT /bookmarks/:id 
* DELETE /bookmarks/:id 

Likes 

* GET /likes
* POST /likes
* DELETE /likes/:id 
* Not sure if it is necessary:
  * PUT /likes/:id 
