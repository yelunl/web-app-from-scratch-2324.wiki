# HTML en CSS

## Neon
I looked at online to learn how to make Neon lines in my design and saw this article in [Css Tricks](https://css-tricks.com/how-to-create-neon-text-with-css/) about how to make a neon sign using only CSS. So I used that to make the neon on my site. And i made the neon signs flicker using css animation.

```html
    <header>
        <div>
            <div class="neonLights purple"></div>
            <h1 aria-label="Who am i?">Who am i?</h1>
            <div class="neonLights purple"></div>
        </div>
    </header>
```

```css
.neonLights {
    height: 0.2rem;
    width: 100%;
    background-color: white;
}

.purple {
    box-shadow: 0 0 0.4rem 0.1rem rgb(194, 49, 219),
        0 0 0.7rem 0.1rem rgb(194, 49, 219),
        0 0 1rem 0.1rem rgb(194, 49, 219);
    animation: onOffPurlple 1.5s infinite;
}

@keyframes onOffPurlple {

    0%,
    18%,
    22%,
    25%,
    53%,
    57%,
    100% {
        box-shadow: 0 0 0.4rem 0.1rem rgb(194, 49, 219),
            0 0 0.7rem 0.1rem rgb(194, 49, 219),
            0 0 1rem 0.1rem rgb(194, 49, 219);
    }

    20%,
    24%,
    55% {
        box-shadow: none;
    }
}
```



I added all the html and necessary information to the website. I added neon lights as a divider to different sections of the website. 

## CSS 3D transform
In order to have at least one interaction I wanted to create a hover effect on music image and let it turn to reveal a button to go to the song. I never created a 3D transformation before so first I googled how to do this. I found in [W3Schools](https://www.w3schools.com/css/css3_3dtransforms.asp) a whole list of all 3D properties I never used before. I tried to apply it immediately to my website, but I got stuck because I had no idea how all the properties work. So I went to [codepen](https://codepen.io/yelunl123/pen/BabPxOP) and started to practise with these properties. One thing I got stuck on the longest was the image rotating and the back of the text disappearing. 

Once I got the hang of it I applied it to my website. 

```css
#music li>div {
    position: relative;
    width: 12rem;
    height: 12rem;
    transform: rotateY(0deg);
    transform-style: preserve-3d;
    transition: 1s;
}

#music li>div:hover,
#music li>div:focus-within {
    transform: rotateY(180deg);
}

#music li>div>div,
#music li>div>img {
    position: absolute;
    backface-visibility: hidden;
}

#music li>div>div {
    transform: rotateY(180deg);
    background: rgba(128, 128, 128);
}
```