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
      *State `session`

# Main Page 
***
## Posts
* `PostIndexContainer` + `PostIndex` 
  * State: `Posts`, `Users`
  * Components 
    * PostInexItem 
      * State: `post[id]` , `User[id]`

   ![a](https://i.imgur.com/tiBo9Xc.jpg)


 * ProfileIndexContainer + ChirpIndex
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)
    