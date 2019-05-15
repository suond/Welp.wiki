```sample state

entities{
  users :{
    1:{ username: "avid_eater", email: "frantic@google.com" },
    2:{ username: "sophia_the_fatty", email: "so3@square.enix}
   },
   
   restaurant: {
	11:{
         name: "The habit", 
         location: "OakVille, CA", 
         owner_id: 1, 
         image_thumbnail: aws.store, 
         opening_time: 10:00am, 
         closing_time: 7:00 pm, 
         photos: [], 
         website: www.thehabit.com, 
         phone_number: 209-985-1234 
        },

   photos: {
	1: { image_url: random.url, photoable_id, 11, photoable_type: restaurant },
	2: { image_url: 2ndrandom.url, photoable_id: 2, photoable_type: user}

   },

   reviews: {
	3: {rating: 5, user_id: 2, restaurant_id: 11, title: "Pretty damn good", body: "lengthy review"},
	4: {rating: 1, user_id: 1, restaurant_id: 12, title: "Actually revolting", body: "worst burger I've ever had"}

   }
 
}