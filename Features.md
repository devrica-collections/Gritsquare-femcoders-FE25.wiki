# Features

### Table of contents
| Feature | Description | Contributor |
|---------|-------------|--------|
| Write a message and post it on homepage | Users can create and submit positive messages to the message board | Elin - Core Team |
| Like others messages | Users can like messages from other community members | Jenny - Core Team |
| Remove messages | Users can delete their own messages from the board | Jenny - Core Team |
| Like animation | When users like a post there is an animation | Bianca - Core Team |
| Bubble sound when new message gets added | Audio feedback plays when a new message is posted | Elin - Core Team |
| Pick a gif with your message | Users can attach GIFs to their messages | Erica - Core team|
| Pick a color of your post it note | When typing message, users can choose the color of their post it note | Emma - Core Team |
| Profanity filter* | Filters out inappropriate language in messages | Mohammed - External |
| Likes leaderboard* | Displays top liked messages and users in a leaderboard | Isak - External  |
| Button to spawn bubbles that can be popped* | Interactive bubble elements that users can click to pop | Elias - External |
| Add emojis to your message* | Users can add emoji reactions to their messages | Jack - External |
| Translate the page feature* | Allows users to translate the entire page into different languages | Ali - External |
| Delay on sending messages, Anti-Spam* | Implements a cooldown period between message submissions to prevent spam | Ali - External |
| Word counter* | Displays the character or word count for messages | Isabelle - External |

*Added by contributor

## Core team features

#### Message Board
#### Liking Messages
#### Removing Messages
#### Like animation
#### Bubble notification
 
```Html (index.html) 
<audio id="notifSound" src="./sound/Bubbles-sound-effect.mp3" preload="auto"></audio>
```

```Javascript (api.js)
const notifSound = document.getElementById("notifSound");
  notifSound.currentTime = 0; 
 notifSound.play().catch(() => {});
```

The code above generates a bubble sound notification every time a message is displayed in the chat. The <audio> element is used to load the bubble sound effect. It is preloaded so it can play immediately when a message appears.  The audio file (Bubbles-sound-effect.mp3) is gathered from https://pixabay.com/sound-effects/search/bubbles/

#### Search for gif and adding to message
```javascript
    if (gifUrl) {
        const gifImg = document.createElement('img');
        gifImg.src = gifUrl;
        gifImg.style.maxWidth = '100%';
        gifImg.style.borderRadius = '8px';
        gifImg.style.marginBottom = '10px';
        noteCard.appendChild(gifImg);
    }

    searchGifBtn.addEventListener('click', async () => {
    clearSelectedGif();
    const search = gifSearchInput.value.trim();
    const gifs = await searchGifs(search);
    displayGifResults(gifs, '#gifResults')
})
```
The code above uses the exported functions from [`modules/gifapi`](https://github.com/devrica-collections/Gritsquare-femcoders-FE25/blob/main/modules/gifapi.js#L24-L79) and its a search button that calls the exported functions. On the main page the gifs are being rendered via liveupdate.

Used with [klipy](https://docs.klipy.com/getting-started)

#### Change color of post it

## Contributor Features

#### Profanity Filter
#### Likes Leaderboard
#### Spawn bubbles and pop them
#### Add emojis to message
#### Translate page
#### Anti-Spam
#### Word counter

## Feature Roadmap
### Planned Features
### Known Issues
### Enhancement Ideas