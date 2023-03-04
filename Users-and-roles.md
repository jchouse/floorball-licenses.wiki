## Roles

### User
* `role: 0-10`
* Can view the information inside the system
* Can request link card for an account to add/edit basic social info about user (Facebook, Instagram, etc)

### Club admin
* `role: 11-20`
* The same as in user 
* Can approve the user's requests to link the player card to the account.
* Can create a request for creating/continue player's license from his club.
* Can create a request for transfer player from his club to the club.

### Finance secretary
* `role: 21-30`
* Can approve requests from club admin by finance.

### License secretary 
* `role: 31-40`
* Can approve requests from club admin by document and info sides.

### Portal admin
* `role: 41-50`
* Can do all by User, Club admin, Finance and License secretaries authorities.
* Can add Club to system
* Can create/continue player's license directly, without reference to a specific club. 
* Can create a transfer from any club to any club.
* Can manage the user's role inside the system. Except for his own role and portal admin role for other users.

### Superuser
* `role: 99`
* Like a God, but a little bit less. 
* Can do all things like other roles.
* Can manage role portal admin.