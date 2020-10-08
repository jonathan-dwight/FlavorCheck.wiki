```js
/
   Splash

/login
   SessionForm

/signup
   SessionForm

/home
   ChirpIndex
      ChirpIndexItem

/flavortown
   BurgerIndex
   BurgerFormComponent

/burger/${burgername}/:id
   BurgerShow
      BurgerShowItem

/user/${username}
   ProfileComponent
      BurgerIndex || BurgerShow (friends burgers post - need opinion)
         BurgerIndexItem || BurgerShowItem
   BurgerFormComponent

/user/${username}/friends
   FriendComponent
