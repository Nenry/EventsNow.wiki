# Function Component Hierarchy
* Root
    * App
        * NavBar
           * Search bar except when on the homepage(initial)
           * Create Event Button
           * Events Index Button
           * User name/Sign Up Display
        * MainPage
           * EventsIndexItem List (Majority)
           * Search bar when on initial home page
           * Create/Edit Forms
        * Footer
          * Linkedin
          * Github   

## NavBar
* NavBar
    * Components:
         * SessionButtonsContainer + SessionButtons
              * State: `session`

## Homepage
   * Route: `/`
   * State: `events`

## UserProfile
* `userContainer`
   * Route: `/users/:id`
   * State: `events`, `tickets`, `bookmarks`

## Events
* `eventIndexContainer` + `eventIndexItem`
     * Route: `/events`
     * State: `events`

* `createEventFormContainer` + `eventForm`
     * Route: `/events/new`
     * State: `errors.eventForm`
* `editEventFormContainer` + `eventForm`
     * Route `/events/:id`
          * State: `errors.eventForm`
* `eventShowContainer` + `eventShow`
     * Route: `/events/:id`
     * State: `events[:id]`, `users[:id]`

## eventSearch
*  `SearchBarContainer`
   
![](https://github.com/Nenry/EventsNow/blob/master/Wireframes/MainPage%20(1).png?raw=true)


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
 





