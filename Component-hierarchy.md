# React Component Hierarchy and Wireframes
***

Functional Component Hierarchy
***

*  `Root`
   * `App`
     * `navBar`
     * `addBottle`
     * `MainPage`
     * `Footer`

## NavBar 
 * Components
   * `SessionButtonContainer` + `SessionButtons` 
      * State `session`

# Main Page 
***
## Posts
* `PostIndexContainer` + `PostIndexItem` 
    * State: `Posts`, `Users`
  * Components 
    * `PostInexItem` 
      * State: `post[id]` , `User[id]` , `drink[id]` , `body`, `image_url`

   ![a](https://i.imgur.com/tiBo9Xc.jpg)


 * `ProfileIndexContainer` + `PostIndexItem`
     * State: posts, users
  * Components:
      * PostIndexItem
        * State: `post[id]` , `User[id]` , `drink[id]` , `body`, `image_url` 

(same view as dashboard, but with different posts from the redux store)

 * `PostShowContainer` + `postShow`
    * State: `post[id]` , `User[id]` , `drink[id]` , `body`, `image_url`

    ![](https://i.imgur.com/aHw4YRj.jpg)

## Session 
 *`SessionFormContainer` + `SessionForm`
   * State: `errors.login`

     ![](https://i.imgur.com/kAb1bES.jpg)