I created a hamburger menu. I wanted to create one that is interactive, when you click on it, the navigation slides in from the right. I also wanted to try to make it accessible with a screen reader. 
This is the html

```html
    <header>
        <div id="navigation">
                <a href="#">
                    <span></span>
                    <span></span>
                    <span></span>
                    <p>Menu</p>
                </a>
            <nav>
                <a href="#">close</a>
                <ul>
                    <li><a href="#intro">About me</a></li>
                    <li><a href="#stats">My Skills</a></li>
                    <li><a href="#strengthWeak">My strengths and weaknesses</a></li>
                    <li><a href="#music">My music</a></li>
                    <li><a href="#socials">My socials</a></li>
                </ul>
            </nav>
        </div>
...
<header
```

To hide the navigation menu from the page I used translateX to keep it out of sight. I used transition so that it animates out and in the page:
```css
header nav {
    transform: translateX(50rem);
    transition: 1s;
    position: absolute;
    background: black;
    padding: 3rem;
    height: 100vh;
    position: fixed;
}
```

When the user clicks on the menu it must start to slide back. For this I used javascript.

```javascript
const hamburgerOpen = document.querySelector('header #navigation a:first-child');
const hamburgerSluiten = document.querySelectorAll('header nav a')
const navigationList = document.querySelector('header nav');

hamburgerOpen.addEventListener('click', () => {
    navigationList.style.transform = 'translateX(0)';
})

hamburgerSluiten.forEach(item => item.addEventListener('click', () => {
    navigationList.style.transform = 'translateX(50rem)';
}))
```




