##Library Management system
this is a library management backendfor the management of users and books
#Routes and the endpoints

##/users
GET:get all the list of usersin the system
POST:create/Register a new user
##/users{id}
GET:get a user by their id
PUT:updating a user by their id
DELETE:delete a user by their id(check if the user still has an issued book)&(is there any fine or penalty to be collected)
##/users/subscription details(id)
GET:get a user subscription details by their id
>>data of subscription
>>valid till?
>>Fine if any?
##/books
GET:get all the books in the system
POST:Add a new book to the system
##/books{id}
GET:get a books by its id
PUT:update a book by its id
DELETE:delete a book by its id
##/books/issued
GET:get all the issued books
##/books/issued/withFine
GET:get all issued books with their fine amount
##subscription types
>>basic(3 months)
>>standard(6 months)
>>premium(12 months)
>>if a user missed the renewal date,then user should be collected with $100
>>if a user misses his subscription,then user is expected to pay $100
>>if a user misses both renewal & subscription,then the collected amount should be $200
##commands
npm init
npm i express
npm i nodemon --save-dev
npm run dev
To restore node-modules and package.lock.json-->npm i/npm install


