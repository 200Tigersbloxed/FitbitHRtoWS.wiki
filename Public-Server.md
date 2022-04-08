# Using Public Servers

This is a comprehensive guide on how to use Public Servers, in replacement for hosting your own local server.

## Preface

It is always recommended to host your own local server if you can, as it reduces strain on the public server used. Public Servers are built to be *backwards compatible* with legacy software supporting FitbitHRtoWS with the use of [Query Strings](https://en.wikipedia.org/wiki/Query_string), or URL Parameters. Most apps will 9/10 support Public Servers, as long as they support TLS 1.2 messaging, the only thing that's different is the url construction.

## NOTE

Public Servers are only available on Version *1.5.0* and above! Please see the [Setup Page](https://github.com/200Tigersbloxed/FitbitHRtoWS/wiki/Setup) for more information on installing the app.

The Public WebSocket Server only supports **TLS 1.2**, meaning that every client must be able to connect securely over the WebSocket. The API does not require TLS 1.2 to get data. (See API section)

## Privacy Notes

The official (hard coded into the app/`fitbit.fortnite.lol`) is the *only* domain you should use for public servers, any other domain is a fraud and should not be trusted. I take data privacy *very seriously* and can say that the Public Server source code does **not** store **any** data sent to it by the fitbit. The only data visible to clients (with the code) is `checkFitbitConnection` and `getHR`, all other messages require the uniquely generated password made by the fitbit.

## Setting your App to use the Public Server

![Settings Page](https://i.imgur.com/oMeEbKd.png)

1) Enable Public Server
2) Set the Public Server Code to *any* string you'd like.
  + It's generally recommended to use only letters, but there's no restrictions on what the code is.
  + The code will be displayed on your watch too
  + **The code cannot be ABCD**
    + ABCD is used for examples and testing (mainly via. the API)
3) Restart the companion
  + Close the app on your watch (if it's open)
  + Close the settings page for the app
  + Wait 5 seconds
  + Start the app on your watch

The top bar should turn purple and you should see your code at the bottom. Note that if someone else is using the same code, your watch will still show connected, but your watch will not update values for the code.

## WS URI Construction

The domain to use for any client would be

`wss://fitbit.fortnite.lol:2096/?code=[your code]`

Replace `[your code]` with the *exact* code you entered for the Public Server Code setting, or displayed at the bottom of the watch app.

## API Documentation

**Note**: This is really more for developers.

### URL Construction

The Base URL looks like

`http(s)://fitbit.fortnite.lol/?code=[your code]`

Replace `[your code]` with the *exact* code you entered for the Public Server Code setting, or displayed at the bottom of the watch app.

Navigating to the URL will return the current Heart Rate for the associated code.

### Checking the Fitbit Connection via. the API

*Coming soon...*

### Testing the connection to the API

GET `http(s)://fitbit.fortnite.lol/?code=ABCD`

The HR should return `100`