# HTML en CSS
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



I added all the html and necessary information to the website. I added neon lights as a devider to different sections of the website. 