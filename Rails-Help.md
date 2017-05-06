Rails Support Wiki

User Authentication
1. redirect_to new_user_session_path : Redirects to /users/sign_in(.:format) [Signin Page]
2. current_user : Returns current(logged in) user Hash
3. user_signed_in? : Checks if the user has signed in
4. before_action :authenticate_user! : Use this in application_controller.rb to perform authentication the first time user hits Spacemonk website.