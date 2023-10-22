# Introduction
Welcome to the Swraps wiki!

**Swraps** is an immersive application designed for music enthusiasts, data lovers, and every Spotify user in between. With the vast amount of music we listen to daily, it's easy to lose track of our unique musical journey. This application aims to bring clarity to your auditory adventures by visualizing your Spotify streaming history in a detailed, engaging, and meaningful manner.

Through here, extra information about the project will be provided to better explain or help guide you through using it yourself.

# Additional instructions

## Spotify Streaming History
As you may have realized by now, Swraps relies entirely on the Streaming History provided from Spotify. Due to the fact it's unavailable to get this information through the API _(due to obvious reasons)_, you need to manually request the data and place it in the project directory.
At some point in the future this step will *most likely* be made significantly easier but for now it shall be like this.

And do note, your data is not being stored or shared in any way other than to produce the final result image with your streaming habits.

1. Go to your [Spotify account page](https://www.spotify.com/hr-en/account/overview/).
2. Under "`Security and Privacy`" choose "`Privacy settings`".
3. At the bottom of the page will be a "`Download your data`" section.
4. Make sure "`Select Account Data`" checkbox is checked, it provides your streaming history for the past year. If you want the extended history, make sure to check the "`Select Extended streaming history`" as well.
5. Click "`Request data`" at the bottom of the page.
6. You will now need to check the email tied to your Spotify account. On it, you will receive an email from Spotify asking you to confirm the request for data. Click "`Confirm`".

Now you need to wait a couple of days, it depends from user to user, Spotify says it won't be longer than 30 days but usually it's done within a week.
When the request is completed, you will receive an `my_spotify_data.zip`archive on your email.

## Placing the StreamingHistory.json files in the project directory

1. From the ZIP, enter the "`MyData`" folder in which you will find `StreamingHistoryX.json` file(s).<br>
_(if multiple JSONs are present, X will be the incremented part. By default, it is 0.)_
2. Extract the file(s) into the `src/api/spotify` directory in the project directory. If it doesn't exist then make sure to create it.
3. If you've done everything correctly, the path should be as such: `swarps/src/api/spotify/StreamingHistoryX.json` and you are able to run the app.
