I want to create a meter element where the value of the meter start at 0 and then goes to the right value of the skills. I had to use the `data-*` attribute and put the right value into it and make the initial value 0. When the meter is displayed, the value should animate to the right value defined in `data-*`. 

First I started using the [intersection observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) to be able to observer when the meter element is displayed. 

```javascript
const observer = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
        const meterElement = entry.target;
        if(entry.isIntersecting) {
            meterElement.value = meterElement.dataset.value;
        } else {
            meterElement.value = 0;
        }
       
    }
    )
}, { threshold: 1 })

const target = document.querySelectorAll('meter');

target.forEach((item) => {
    observer.observe(item);
})
```

It works but the value changes way too fast. So i tried adding transition is CSS:

```css
#stats meter {
...
    transition: 4s;
    transition-delay: 4s;
}
```

That didn't work. After some googling and finding a [stackoverflow solution](https://stackoverflow.com/questions/4082903/is-it-possible-to-use-css3-transition-to-animate-the-value-of-a-meter-tag) I found out that I put the transition on the wrong element

```css
#stats meter::-webkit-meter-optimum-value {
...
    transition: 2s;
    transition-delay: 400ms;
}
```
