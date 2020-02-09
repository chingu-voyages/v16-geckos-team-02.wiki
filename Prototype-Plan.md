Lets layout some suggestions for how to get our prototype started. Please add/edit if you think of anything.

# sandbox
Please use the setup/prototype-sandbox branch as a base to begin the prototype and to edit/play/discuss how we might better setup our prototype

# needed features
* a data store - this will be a central point to read/write data for dashboards and widgets, later we'll make this persistent by reading/writing to local storage.
* Dash Navigation - this only needs to display the active dash title, later it'll work to add/remove/navigated between dashboards
* Dash - loads array of Widgets
* Widget - only Sticky type for prototype 
* Sticky (Widget type) - this is a element that accepts an input and assigns to a type (only Text type for prototype)
* Text (Sticky type) - formats input into a textarea element

# design 
## mockup
* Check out the mockup design [mockup in XD](https://xd.adobe.com/view/9aac29cf-3156-4cca-7fa8-f2eaf750a8ad-ec9d/) it's got more features then we'll do for the prototype but will give some idea of what we're aiming to do

## wireframe
![dashboard-wireframe (2).png](https://images.zenhubusercontent.com/5e397fb29920ec321a6296ee/2ebf2283-3c1f-4e1c-83b0-aad5370fa71c) again it's got more features then we'll do for the prototype but will give some idea of what we're aiming to do

## flow (bare/needs)
- Dashboard
    - Dashboard Nav
        - Set a name/title 
    - Widgets Board
        - Widget generic component:
            - Sticky generic component:
                - Set initial input 
                - Self assign a type based on input
                  - Text type (displays in textarea)
                  - Default type (displays a text input)
    - Widget Menu
        - Add a widget
            - List Possible Widgets (Sticky)
        - Activate widget removal
            - Reveal trash button in every widget
        - Deactivate widget removal 
            - Hide trash button in every widget

# styling 
For now we'll style mainly to position elements and remove default styles from buttons/links/inputs/textarea...