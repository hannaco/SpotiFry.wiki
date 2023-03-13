# SpotiFry User Manual

## Accessing the Application
Our application is available at https://spotifry-app.herokuapp.com/
Currently, accounts need to be whitelisted to be able to use all of our application functionalities. Please contact that team if you would like your account to be whitelisted.

## Usage
### Getting started
<img width="1440" alt="login" src="https://user-images.githubusercontent.com/64052858/224811665-39dcac4c-2a24-4031-b8f3-47892795bd1b.png">

Once you have access the app, click "Login to Spotify". You will then be prompted to connect your Spotify account to SpotiFry. At the bottom, our navigation bar has the following options.

- Home: This is the home page, welcoming the user and prompting you to create a default playlist based on your current listening.
- Customize: This page is where you are able to create customized playlists.
- Result: This is where you are able to view the previous five playlists generated with SpotiFry.
- Meet the Team: This page introduces the team behind the applciation.
- Log Out: This logs you out.

### Creating Playlists
There are two methods for creating playlists: default playlists based on your current listening, or a custom playlists, where you are able to seed it with a genre or artist, and customize other parameters.

### Default Playlists
<img width="1291" alt="create default" src="https://user-images.githubusercontent.com/64052858/224813913-f76da7f9-fb6f-47bc-9f46-ef9214a4dace.png">
On the home page, the user will see the option to create playlists with their top artists. By clicking the button, our application will fetch their top artists and create a playlist, which will then be displayed to the user.
<img width="1293" alt="default playlist" src="https://user-images.githubusercontent.com/64052858/224814153-731215eb-025a-4f64-8a7a-3b3e3a11dda5.png">
By clicking on the playlist cover, the user will be redirected to Spotify, where they can listen to their new playlist.
<img width="1292" alt="default playlist spotify" src="https://user-images.githubusercontent.com/64052858/224814275-37fdbc79-eb8f-4748-9169-f61a26100487.png">

### Custom Playlists
For users that want a more personalized listening experience, they can choose to create a custom playlist under the "Customize" option. They will be shown the page below.
<img width="1292" alt="customize" src="https://user-images.githubusercontent.com/64052858/224814452-4672cc7d-4650-4a68-bbed-87e489b39fcb.png">
Users can input a playlist title, Recommended Artist, Recommended Genre, as well as other parameters that change the sound of the playlist. Clicking "Generate" will send their choices to our application to create a custom playlist. Similarly, this playlist will be displayed to the user.
<img width="1291" alt="custom playlist" src="https://user-images.githubusercontent.com/64052858/224814767-1a3dc6de-b29c-40c4-9c4a-1b8787fb5512.png">
Clicking on the playlist cover will show them the playlist in Spotify.
<img width="1292" alt="custom playlist spotify" src="https://user-images.githubusercontent.com/64052858/224814833-79e4b6d2-5877-418d-8b6e-5e37f14f58b7.png">

## Results
Finally, the user can navigate to the "Results" page, which shows them five previously generated playlists. They can follow these links to Spotify and listen.
<img width="1291" alt="results custom" src="https://user-images.githubusercontent.com/64052858/224815071-b914a20c-d18a-479d-bbca-936e31fa2b75.png">

## Errors and Troubleshooting
<img width="1440" alt="error" src="https://user-images.githubusercontent.com/64052858/224816389-d1919bb7-a370-46da-8f85-11674b4657bb.png">
If any errors are encountered, please make sure that we have whitelisted your account and all parameters are valid. If the issue persists, contact our team so we may remedy the errors.

## Logging Out
The user can log out by clicking "Log Out" in the bottom right corner. After doing so, they will be redirected to the Login page.