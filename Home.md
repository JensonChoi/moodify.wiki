# HOW IT WORKS

# HOW TO INSTALL/DEPLOY
### FRONTEND
In order to start the frontend locally:
1. Run `npm install` to install node modules
2. Create a `.env` file at the root directory
> Within the file, add `REACT_APP_ENVIRONMENT=local`
3. Run `npm start`

### BACKEND
In order to start the backend locally:
1. Change the directory to the server using `cd server` 
2. Run `npm install` to install the relevant node modules
3. Create a `.env` file 
3. Create a project on the [Spotify Developer Portal](https://developer.spotify.com/dashboard/)
> Set up Spotify Credentials:
> > Within your `.env` file, put your `CLIENT_ID` and `CLIENT_SECRET`.
> > Within the settings of your Spotify project, add [http://localhost:8888/callback/](http://localhost:8888/callback/) as a redirect URI in the settings of your project.
4. Set up OpenAI credentials:
> Login/sign up to [platform.openai.com](http://platform.openai.com).
> Go to Personal > View API Keys > Create new secret key.
> Add `OPEN_API_KEY={your secret key}` to the .env file.
> > Your .env file should look like this:
> > > ![205EF5F2-1575-4DC6-8335-9BE37F05944C_4_5005_c](https://user-images.githubusercontent.com/33337211/226211855-f77fe33d-e95d-487f-9c1b-b67f4d076aee.jpeg)
5. Run `node app.js` to start the server


# HOW TO USE THE APP
### LOGIN
Upon deploying the application, users are taken to a login page within Moodify. Upon pressing the login button, they are redirected to Spotify's authentification. Providing access to their Spotify account allows the application to create customized playlists based on the user's listening history. 

![0DFC761E-E345-4050-907A-F63AA3A10171_1_105_c](https://user-images.githubusercontent.com/33337211/226210565-517a5d86-b5af-4009-85b5-f5baf40d3f37.jpeg)

![B390DA4F-B8C1-41AC-AE2C-9D4EE98283A8_1_105_c](https://user-images.githubusercontent.com/33337211/226210519-2734a0eb-bee3-4fc5-b2e6-ea6393a66e56.jpeg)

### GENERATE PLAYLIST
By utilizing the Navigation Bar at the top of the page, users are able to traverse to the "generate" page. They are then presented with a form where they are able to enter a mood - the application will utilize the mood as well as Spotify's API to create a personalized playlist for the user. They are then automatically redirected to the results.  

![C499DF22-200B-44E9-A0A2-8D2D0F7FAC79_1_105_c](https://user-images.githubusercontent.com/33337211/226210273-fbf2a5a8-c355-4e88-aabb-e63fe7d13b04.jpeg)

### RESULTS
Within the "results" page, each of the tracks within the playlist is displayed including information on the album cover, song title, artist, album name, and duration. A playlist name is produced from the mood as well as AI-generated art for the playlist cover. From there, the user has the ability to either add the playlist to their Spotify library - as reflected below - or generate another playlist.  

![BAE38F5E-2BF3-4DFE-ADE2-802EBB917E62_1_105_c](https://user-images.githubusercontent.com/33337211/226210281-edb804d1-7fcb-47d8-af1c-205249d54ca4.jpeg)

![306BF8CF-D918-4B16-8DBE-EC9FE9095440_1_105_c](https://user-images.githubusercontent.com/33337211/226210294-8b1a0263-ea5e-4847-9f4d-58eab2e40aca.jpeg)

![933D14DC-F748-4CFF-829D-5A918BE86044_1_105_c](https://user-images.githubusercontent.com/33337211/226210301-1a3a6f45-efcf-40a3-b980-dc6e18b0758a.jpeg)
