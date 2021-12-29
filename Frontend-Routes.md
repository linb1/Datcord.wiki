
## Organization for Frontend Components:

* Root
    * App
        * `ServerNav` 
            * `Server`
        * `ProfileNav` 
        * `[Main Component] `
#

The following routes will be defined in the `App` Component and will be rendered within `[Main Component]`.
the `ServerNav` and `Server` components will not be rendered for `/`, `/signup`, or `/login` routes.

## If not logged in:

* `/`
    * `Splash`
        * `Login`
* `/login`
    * `LoginForm`
* `/signup`
    * `SignUpForm`

## If logged in:

* `/@me`
    * `ServerNav`
        * `Server`
    * `DirectMessageNav`
        * `Friend`
    * `FriendNav`
        * `User`

* `/@me/:directMessageId`
    * `Chat`
        * `Message`
        * `MessageBox`
* `/channels/:channelId`
    * `ChannelNav`
        * `Channel`
    * `Chat`
        * `Message`
        * `MessageBox`
    * `MemberNav`
        * `User`

## Modals

* Settings