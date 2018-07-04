# Sample State
{
    entities: {

      posts: {
        1: {
         id: 1,
         body: "Drinking Lagavulin 16yr",
         location: Kingston Hall, NYC
         author_id: 11,
       },


       2: {
         id: 2,
          body: "Nothing like a Laphroig neat keep those rocks away from me glass",
          location: Coops, New Orleans, LA
         author_id: 25
      }
 
          

    users: {
      11: {
        id: 11,
        username: "Macleod",
        img_url: "https://i.ytimg.com/vi/KbATiiVx4zQ/hqdefault.jpg"
      },


      15: {
        id: 15,
        username: "Dutchess",
        img_url: "http://blog.baxterofcalifornia.com/wp-content/uploads/2016/03/Archer-Shaving1.jpg"
      }
    }
  },


   ui: {
    loading: true/false
   },


    errors: {
      login: ["Sorry Lad, Maybe try again"],
      chirpForm: ["If ya don't say nothing, Ya cant post nothing"],
    },

    session: { currentUserId: 15 }
  }