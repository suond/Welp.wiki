```sample state

entities{
     users :{
        1:{ username: "avid_eater", email: "frantic@google.com", friends_id: ["2"] },
        2:{ username: "sophia_esteed", email: "so3@square.enix friends_id: ["1"] }
     },
   
     restaurant: {
	11:{
         name: "The habit", 
         location_id: 1
         owner_id: "1", 
         image_thumbnail: "aws.store", 
         opening_time: "10:00am", 
         closing_time: "7:00 pm", 
         website: "www.thehabit.com", 
         phone_number: "209-985-1234",
         review_ids: ["3","4"] 
        },
        
     },
   
     location: {
         1: {restaurant_id: 1, lng: 33.2345601 , lat: -121.234318}
     }
     reviews: {
	 3: {rating: "5", user_id: "2", restaurant_id: "11", title: "Pretty damn good", body: "lengthy review"},
	 4: {rating: "1", user_id: "1", restaurant_id: "12", title: "Actually revolting", body: "worst burger I've ever had"}

      },

session: {
           1: { currentUserId: "1"}
}
 
