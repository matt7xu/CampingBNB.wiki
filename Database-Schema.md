<img width="765" alt="Screen Shot 2023-09-13 at 9 48 42 PM" src="https://github.com/matt7xu/CampingBNB/assets/97821049/35f996a2-1137-4e2d-83c0-c7fe3c193e43">


## Table spots 
*   id integer [primary key]
*   ownerId integer
*   address varchar
*   city varchar
*   state varchar
*   country varchar
*   lat decimal
*   lng decimal
*   name varchar
*   description varchar
*   price integer
*   createdAt timestamp
*   updatedAt timestamp


## Table bookings 
*   id integer [primary key]
*   spotId integer
*   userId integer
*   startDate timestamp
*   endDate timestamp
*   created_at timestamp
*   updated_at timestamp


## Table users 
*   id integer [primary key]
*   firstName varchar
*   lastName varchar
*   email varchar
*  username varchar
*   password varchar
*   createdAt timestamp
*   updatedAt timestamp


## Table reviews 
*   id integer [primary key]
*   userId integer
*   spotId integer
*    review varchar
*   stars integer
*   createdAt timestamp
*   updatedAt timestamp


## Table spotImages 
*   id integer [primary key]
*   spotId integer
*   url varchar
*   preview boolean
*   createdAt timestamp
*   updatedAt timestamp


## Table reviewImages 
*   id integer [primary key]
*   reviewId integer
*   spotId integer
*   url varchar
*   createdAt timestamp
*   updatedAt timestamp
