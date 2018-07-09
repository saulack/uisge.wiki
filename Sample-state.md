{

`entities`: {

     users: { 

      1: { id: 1,

          username: "Macleod14",

          email: "therecanbeonlyone@gmail.com",

          imgUrl: http://www.images.com/thispareticularusersimage/,

          postIds: [1, 7, 15, 92]
        },

      2:{ id: 2,

          username: "Canceco",

          email: "noimnotjose@yahoo.com",

          imgUrl: "http://www.images.com/whousesyahoo/",

          postIds: [12, 4, 18, 14]

        }

      },

     `posts`: { 

      3: { id: 3

           body: "Thats yummy in my tummy"

          authorId: 7 

          drinkId: 22 

          rating: 4.7

          imageUrl: "http://www.picsofstuff.com/laphroigisdelicious"

          location: "Kingston hall, New York, NY"

         },

    12: { id: 12

          body: "thats one smokey meatball"

          authorId: 2 

          drinkId: 13 

          rating: 5

          imageUrl: "http://www.picsofstuff.com/itdoesntgetbetterthanlagavulin"

          location: "Little Mimis, New Orleans, LA"
 
         }

       },

     `bottles`: { 

        13: { id: 13 

              bottle: "Lagavulin 16yr"

              type: "Islay single malt"

              region: "Islay"

              ratingId: 5,

              postIds: [12, 87, 44]

            },

         10: { id: 10 

               bottle: "The Peat Monster"

               type: "Blend"

               region: "Caol Ila"

               ratingId: 4.5,

               postIds: [8, 16, 50]

              }

         }

      },

 `ui`: {

     loading: true/false

     },

`session`: { 

           currentUserid: 33 

         },


`errors`: { 

         login: ["User, or Password is incorrect. Please try again"]
 
        }

}