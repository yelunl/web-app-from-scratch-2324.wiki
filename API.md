One of the requirements for this project is to use an API. I chose to try out the Spotify API, because I already had some experience with calling an API and I have read that Spotify is a little bit more complex than others, so I challenged myself to try this one out. It was pretty difficult to get it done using the guide from Spotify site itself, because it didn't have examples with javascript in it, only curl. So I searched the internet to find a way to use the Spotify API with javascript and came across this Youtube video from [Avery Wicks](https://www.youtube.com/watch?v=SbelQW2JaDQ). This helped me to make the API work. 

Here is the code. First i need to get the token:

```javascript
const getToken = async () => {
    try {
        const response = await fetch(
            "https://accounts.spotify.com/api/token",
            {
                method: "POST",
                headers: {
                    "Content-Type": "application/x-www-form-urlencoded",
                    Authorization:
                        "Basic " + btoa(clientId + ":" + clientSecret),
                },
                body: "grant_type=client_credentials",
            },
        );

        const jsonResponse = await response.json();
        return jsonResponse.access_token;
    } catch (err) {
        console.log(err);
    }

}
```

The I create a header that needs the token:

```javascript
const createHeader = async (apiToken) => {
    return {
            method: "GET",
            headers: {
                Authorization: `Bearer ${apiToken}`,
            },
        };
}
```

Then I can call the playlist from my Spotify playlist:

```javascript
const getPlaylistItems = async (requestHeader) => {
    try {
        const response = await fetch('https://api.spotify.com/v1/playlists/6nlXed0mS4PF6yMql9ReOK/tracks', requestHeader);
        const jsonResponse = await response.json();
        // console.log(jsonResponse.items)
        return jsonResponse.items;
    } catch(err) {
        console.log(err)
    }
}
```

The tracks in the playlist and the information that I need to display on the website I save it in a objects:

```javascript
const collectDataApi = (musicItems) => {
    const apiData = musicItems.map(item => {
        const nameSong = item.track.name;
        const nameArtist = item.track.artists[0].name;
        const imageAlbum = item.track.album.images[0].url;
        const link = item.track['external_urls'].spotify;
        return {nameSong, nameArtist, imageAlbum, link}
    });
    return apiData;
}
```

I call all these functions in a certain order so that i get the tracks in the playlist:

```javascript
 const callApi = async () => {
     const apiToken = await getToken();
     const requestHeader = await createHeader(apiToken);
     const musicItems = await getPlaylistItems(requestHeader);
     collectDataApi(musicItems);
 };

 callApi()
```

## Safely securing my secret keys

My secret credentials were out in the open, so for me to safely secure it I had to run a server and make the API call from there and hold my credentials. I had a hard time doing that so asked my classmate Monoah for help to do this.
 
In order to safely secure the keys I had to use Express to start a server and call the API. All the functions of the Spotify API had to be transferred to to server. Then in the `/` route I called all the functions:

```javascript
app.get('/', async (req, res) => {
    const apiToken = await getToken();
    const requestHeader = await createHeader(apiToken);
    const musicItems = await getPlaylistItems(requestHeader);
    const result = collectDataApi(musicItems);

    console.log(result)
    res.send(result)
    })
```

Then to secure my credentials I installed 'dotenv' and created a `.env` and put my credentials in there. I put the `.env` in '.gitignore` so now i can safely push my server to github. 

After that I used vercel to put it online, and used the link to fetch the data to my project in the front-end. To display the data i created a function that handles how the data should be displayed.

```javascript
const addToHtml = (apiData) => {
    const musicList = document.querySelector('#music ul');
    apiData.forEach(item => {
        const list = document.createElement('li');
        const div = document.createElement('div');
        const divBack = document.createElement('div');
        const linkBack = document.createElement('a');
        const img = document.createElement('img');
        const h3 = document.createElement('h3');
        h3.textContent = `${item.nameArtist} ${item.nameSong}`;
        img.src = item.imageAlbum;
        img.setAttribute('alt', `cover ${item.nameArtist} ${item.nameSong}`);
        linkBack.textContent = `play song`;
        linkBack.setAttribute('href', `${item.link}`)
        linkBack.setAttribute('target', '_blank')
        list.appendChild(div)
        div.appendChild(img);
        div.appendChild(divBack);
        divBack.appendChild(linkBack);
        list.appendChild(h3);
        musicList.appendChild(list);
    });
}
```

Many days later i found a faster and shorter way to write this last bit of code.

```javascript
const addToHtml = (apiData) => {
    const musicList = document.querySelector('#music ul');
    apiData.forEach(item => {
        musicList.innerHTML += `
        <li>
            <div>
                <img src="${item.imageAlbum}" alt="cover ${item.nameArtist} ${item.nameSong}" />
                <div>
                    <a href="${item.link}" target="_blank">Play song</a>
                </div>
            </div>
            <h3>${item.nameArtist} ${item.nameSong}</h3>
        </li>`
    });
}
```