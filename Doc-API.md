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



## User's Vehicles
**GET** _/users/:user_id/vehicles_ 
* Result `{ vehicles: [] }`
* Error `{ message: "" }`

**POST** _/users/:user_id/vehicles_
* Body `{ name: "", ... }`
* Result `{ message: "Vehicle has been created", vehicle: {} }`
* Error `{ message: "Vehicle hasn't been created" }`

**PUT** _/users/:user_id/vehicles_
* Body `{ name: "", ... }`
* Result `{ message: "Vehicle has been modified", vehicle: {} }`
* Error `{ message: "" }`

**DELETE** _/users/:user_id/vehicles_
* Result `{ message: "Vehicle has been deleted", vehicle: {} }`
* Error `{ message: "" }`