1. RAWG request
> A GET request for all the games is sent to the RAWG API. This API responds with JSON data containing the information about the games.
2. Signup 
> Signup function just calls the firebase authentication function to create a new user. After this a createProfile function is simply called, which will create a profile for the user. No input parameters are needed and no response is given.
3. Edit profile
> When a user edits their profile, all the changed information is captured in a function and this function then updates all these values in the database. No response is given.
4. Customize profile
> When a user customizes their profile, all the changed information is captured in a function and this function then updates all these values in the database. No response is given.
5. View profile
> Calls an accessDatabase function with the user's uid as input. This returns all the profile data for the specific user in JSON format.