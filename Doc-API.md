# Liste des routes
## User
**GET** _/users/_ 
* Result `{ users: [] }`
* Error `{ message: "" }`

**GET** _/users/:user_id_
* Result `{ user: {} }`
* Error `{ message: "" }`

**POST** _/users/_
* Body `{ name: "", ... }`
* Result `{ message: "User has been created", user: {} }`
* Error `{ message: "User hasn't been created" }`

**PUT** _/users/:user_id_
* Body `{ name: "", ... }`
* Result `{ message: "User has been modified", user: {} }`
* Error `{ message: "" }`

**DELETE** _/users/:user_id_
* Result `{ message: "User has been deleted", user: {} }`
* Error `{ message: "" }`