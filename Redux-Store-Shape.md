```js
store = {
  session: {},
  businesses: {
    allBusinesses: {
      [businessId]: {
        businessData
      }
    },
    singleBusiness: {
      businessData,
      BusinessImages: [imagesData],
      Owner: {
        ownerData
      }
    }
  },
  reviews: {
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Business: {
          businessData,
        },
        ReviewImages: [imagesData],
      },
    },
    business: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
  },
};
```