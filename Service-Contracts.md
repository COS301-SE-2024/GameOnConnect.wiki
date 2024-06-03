// work in progress -  So far just made a list of items we need to keep in mind
1. RAWG request
2. Signup 
> Signup function just calls the firebase authentication function to create a new user. After this a createProfile function is simply called, which will create a profile for the user. No input parameters are needed and no response is given.

3. Edit profile
4. Customize profile
5. View profile
> Calls an accessDatabase function with the user's uid as input. This returns all the profile data for the specific user in JSON format.