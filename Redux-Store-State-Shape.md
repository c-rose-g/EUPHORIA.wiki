Here is the redux store state shape

store = {
session:{
   user:{
    id, 
    username, 
    first_name,
    last_name, 
    email, 
    profile_pic
    product_cart: {
     product_cart_id:[product_cart_items]
    }
  }
}
sesson:{
  user:{
    id:number,
    firstName:string,
    lastName:string,
    username:string,
    email:string,
    token:string
  }
}
users: {
    id, 
    username, 
    first_name,
    last_name, 
    email, 
    profile_pic
    product_cart: [product_cart_items]
    current_user: [session_user_id]
}
reviews:{

}