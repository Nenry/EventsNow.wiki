# Function Component Hierarchy
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`   

## NavBar
* NavBar
    * Components:
         * SessionButtonsContainer + SessionButtons
              * State: `session`

## Homepage
   * Route: `/`
   * State: `events`

![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/MainPage%20(1)%20copy.png?raw=true)

## UserProfile
* `userContainer`
   * Route: `/users/:id`
   * State: `events`, `tickets`, `bookmarks`

![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/ProfileView%20(1).png?raw=true)

## Events
* `eventIndexContainer` + `eventIndexItem`
     * Route: `/events`
     * State: `events`

![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/EventsIndexContainer%20(2).png?raw=true)

* `createEventFormContainer` + `eventForm`
     * Route: `/events/new`
     * State: `errors.eventForm`

* `editEventFormContainer` + `eventForm`
     * Route `/events/:id`
          * State: `errors.eventForm`
![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/EventsIndexContainer%20(2).png?raw=true)


* `eventShowContainer` + `eventShow`
     * Route: `/events/:id`
     * State: `events[:id]`, `users[:id]`

## eventSearch
*  `SearchBarContainer`
   



## Session Page
* `sessionContainer` + `userForm`
     * State: `errors.signUp`
![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/SessionForm%20(2).png?raw=true)





# Old
## Event Creation/Update
* Event Form
  * Create Event Form Container
     * Publish Button
  * Edit Event Form Container
     * Save Button
![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/NeworEditPage.png?raw=true)


## Event Show Page
* Event Show Container
   * Edit/Delete Buttons
![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/ShowPage.png?raw=true)
 





