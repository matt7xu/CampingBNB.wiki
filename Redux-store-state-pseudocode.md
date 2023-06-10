session:
  user:

    id
    email
    firstName
    lastName
    username

spots:

    id
    address
    avgRating
    city
    state
    country
    description
    lat
    lng
    name
    price
    previewImage
    ownerId
    createdAt
    updatedAt

reviews:
  
    id
    review
    spotId
    stars
    createdAt
    updatedAt
    userId
    ReviewImages:
      id
      url
    User:
      id
      firstName
      lastName

images:

    id
    preview
    url