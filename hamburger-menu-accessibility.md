when navigating over the hamburger menu with a screenreader, the screenreader read everything even when the navigation is hidden. I googlegled how to make a more acceccible hamburger menu. I found [this links](https://uxdesign.cc/create-an-accessible-hamburger-menu-869b0301cfd7) how to do that. I used aria-hidden en aria-controls. This is what it looks like.

```html 
        <div id="navigation">
                <a href="#" aria-expanded="false" aria-controls="menuList">
                    <span></span>
                    <span></span>
                    <span></span>
                    <p>Menu</p>
                </a>
            <nav id="menuList" aria-hidden="true">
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
```

When the user clicks on the menu, the values of these properties changes. 

```javascript
const hamburgerOpen = document.querySelector('header #navigation a:first-child');
const hamburgerSluiten = document.querySelectorAll('header nav a')
const navigationList = document.querySelector('header nav');

hamburgerOpen.addEventListener('click', () => {
    navigationList.style.transform = 'translateX(0)';
    hamburgerOpen.setAttribute('aria-expanded', 'true');
    navigationList.setAttribute('aria-hidden', 'false');
})

hamburgerSluiten.forEach(item => item.addEventListener('click', () => {
    navigationList.style.transform = 'translateX(50rem)';
    hamburgerOpen.setAttribute('aria-expanded', 'false');
    navigationList.setAttribute('aria-hidden', 'true');
}))
```

Now it works.