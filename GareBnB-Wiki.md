# Database Schema Design

<img src=https://i.imgur.com/FTq6PWH.png>

***

# [API Documentation](https://github.com/garydsong/API-Authenticate-Me/tree/main/backend#api-documentation)

# Feature
### Spots
Required 1st feature with Full CRUD

### Reviews 

# Redux State Shape
```js
store = {
  session: {},
  allSpots: {
    [spotId]: {
      spotData,
    },
    optionalOrderedList: [],
  },

  singleSpot: {
    spotData,
    SpotImages: [imagesData],
    Owner: {
      ownerData,
    },
  },

  spotReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    },
    optionalOrderedList: [],
  },

  userReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      Spot: {
        spotData,
      },
      ReviewImages: [imagesData],
    },
  },

  spotBookings: {
    [bookingId]: {
      bookingData,
    },
    optionalOrderedList: [],
  },

  userBookings: {
    [bookingId]: {
      bookingData,
      Spot: {
        spotData,
      },
    },
    optionalOrderedList: [],
  },
};
```