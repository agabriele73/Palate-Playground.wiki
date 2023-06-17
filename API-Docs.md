Recipe Routes:

* GET /recipes
  * ``` 
      Recipes: [
           {
              id: 1,
              owner_id: 1,
              bookmark_id: 1, /* if not part of book mark will be null */
              title: 'Chicken with Roasted Veggies',
              protein: 'Poultry',
              steps: 'first you want to start by cleaning up your chicken....',
              ingredients: '1 whole chicken, 2 tsp of paprika, 8oz of carrots...',
              prep_time: '20 minutes',
              cook_time: '45 minutes',
              steps_link: 'youtube.com',
              images: [image.url, ....]
           }....
       ] 
     ```  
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
  * ``` 
       Comments: [
          {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2,
          recipe_id: 1,
          CommentImages: [
                { id: 1, img: image.url, comment_id: 1}
           ]
          }, .....
        ] 
    ```
* POST /comments
  * ```
         {
          id: 1,
          comment: 'i tried this recipe last night it was so good and my family loved it also'
          user_id: 2,
          recipe_id: 1
          }
    ```
* PUT /comments/:id
  * ```
         {
          id: 1,
          comment: 'I tried this recipe last night it was so good and my family loved it also!!'
          user_id: 2
          recipe_id: 1
          }
    ```
* DELETE /comments/:id
  * ` { message: 'Successfully deleted' } ` 

BookMark routes:

* GET /bookmarks
  * ```
      Bookmarks: [
               {
                 id: 1,
                 owner_id: 1,
                 bookmark_name: 'MyGOTO',
                 recipes: [
                           {recipes that are part of a bookmark},
                           ..... 
                          ]
               }
     ]
    ```
* POST /bookmarks
  * ```
          {
                 id: 1,
                 owner_id: 1,
                 bookmark_name: 'MyGOTO',
          }
    ```
* PUT /bookmarks/:id
  * ```
          {
                 id: 1,
                 owner_id: 1,
                 bookmark_name: 'My go tos',
          }
    ``` 
* DELETE /bookmarks/:id
  * ` { message: 'Successfully deleted' } ` 

Likes 

* GET /likes
  * ```
       Likes: [
                 {
                   id: 1,
                   user_id: 1,
                   like: True,
                   recipe_id: 1,
                   user_id: 1
                 }
              ]
    ```
* POST /likes
  * ```
         {
            id: 1,
            user_id: 1,
            like: True,
            recipe_id: 1,
            user_id: 1
          }
    ```
* DELETE /likes/:id
  * ` { message: 'Successfully removed like' } `
* Not sure if it is necessary:
  * PUT /likes/:id 
