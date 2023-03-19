# HOW IT WORKS
### AUTHENTICATION
Upon being taken to the initial login page, there is a button that redirects users to the Spotify authentification page where the user is able to enter their Spotify login details. This also utilizes the login endpoint within the backend before redirecting to the callback endpoint. Within this function, the program requests the refresh and access tokens upon verifying state parameters allowing the tokens to later be utilized to access the Spotify Web API. 

### <img width="407" alt="Screen Shot 2023-03-19 at 4 11 14 PM" src="https://user-images.githubusercontent.com/33337211/226215628-69c2fc20-5920-462c-97a3-5af0a56fc513.png">

### PLAYLIST GENERATION
Within the "generate" page of the frontend, a MoodForm component is utilized. This component contains a React form that upon entry of a mood and submission, will generate a personal playlist for the user. It utilizes the endpoint personal_generate. The endpoint's function will utilize the access token to gain the user's seed artists utilizing the Spotify Web API's getMyTopArtists(). Then, the seed artists, the seed genre - the mood, and the maximum number of songs are passed to getRecommendations() of the Spotify Web API to generate a JSON containing a list of 20 tracks based on the mood. This information is passed from the MoodForm component to the Results page in which a React table is utilized to parse and display the relevant info of each track including album art, song title, artists, album name, and duration.

### <img width="352" alt="Screen Shot 2023-03-19 at 4 10 45 PM" src="https://user-images.githubusercontent.com/33337211/226215611-d2ba21ce-067c-42b8-8564-aab6e1da4ef9.png">

### <img width="530" alt="Screen Shot 2023-03-19 at 4 11 41 PM" src="https://user-images.githubusercontent.com/33337211/226215659-17943b7f-d426-4625-97b5-eb7c39e8e53f.png">

### PLAYLIST ART GENERATION
When displaying the playlist on the Results page, the playlist cover is also generated utilizing an AI art generator. Within the MoodForm component, Axios is utilized to send a post request to the generate_art endpoint specifying the mood. This utilizes Open AI API's function createImage() to create unique album art based on the mood. This URI is parsed and eventually passed to the Results page. 

### <img width="499" alt="Screen Shot 2023-03-19 at 4 12 13 PM" src="https://user-images.githubusercontent.com/33337211/226215687-a1501021-a5cf-4da1-957e-da7f8009c25e.png">

### <img width="358" alt="Screen Shot 2023-03-19 at 4 12 41 PM" src="https://user-images.githubusercontent.com/33337211/226215700-5ee5b047-662f-4ad6-9fcf-8299d78c947b.png">

### ADDING TO SPOTIFY PLAYLIST
After the playlist is displayed on the Results page, there is the option of adding it to a user's Spotify library. In order to do so, the frontend utilizes Axios to pass the name, description, and track URIs to the save_playlist endpoint. Within this function, the Spotify Web API's function createPlaylist() is called to create a playlist and produces a playlist ID. The Spotify Web API function addTrackstoPlaylist() is then called to add each of the tracks to the newly generated playlist.

### <img width="476" alt="Screen Shot 2023-03-19 at 4 13 31 PM" src="https://user-images.githubusercontent.com/33337211/226215742-c7a4664f-21af-4549-900e-446017f3bebe.png">

### <img width="495" alt="Screen Shot 2023-03-19 at 4 13 51 PM" src="https://user-images.githubusercontent.com/33337211/226215759-4b37f0a3-52b8-45ec-8a4f-188890dfe3af.png">

### NAVIGATION
As for navigation between the pages, a React router is utilized. A NavBar component is created specifying each of the potential routes. 

### <img width="450" alt="Screen Shot 2023-03-19 at 4 14 17 PM" src="https://user-images.githubusercontent.com/33337211/226215779-9910baac-e367-4d05-aadf-cd5871ec48a1.png">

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
> > Within the settings of your Spotify project, add [http://localhost:8888/callback/](http://localhost:8888/callback/) as a redirect URI.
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

![77787EEB-FF65-4489-9EA1-17FB4DAB7AC6_1_105_c](https://user-images.githubusercontent.com/33337211/226213803-f698ebe2-3105-45af-a747-c5ce37b86cf6.jpeg)


