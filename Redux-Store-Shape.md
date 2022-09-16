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