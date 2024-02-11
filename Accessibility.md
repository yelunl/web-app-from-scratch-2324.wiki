# Accessibility

I tested my site with VoiceOver to see if my site is accessible for people who use a screenreader to navigate a website.
Here is what is found:
* Heading 1 'WHO AM I?' is spelled instead of read as one sentence.
* Not clear which list is strength and which one is weakness. I only used color to indicate strength and weakness. 
* When focused on the links on the back of each song image, the link is not shown. It should turn to show the link.

I tested the website by using tab
* The outline is the default black outline which isn't very clear on a dark themed website.

## What I have changed
* To make it read the heading as one sentence I used `aria-label="Who am i?"`. I first tried to use lowercase letter is my html and the use `text-transform` in CSS to transform it into uppercase but that didn't work. So label did the trick. 
* I added a heading for each list to indicate which one is strength and which one is weakness 
* When links at the back of song image is focused the image turns to show the link. I used `focus-within`
```css
#music li>div:hover,
#music li>div:focus-within {
    transform: rotateY(180deg);
}
```

* I made the outline of the focused element more visible. I used a yellow neon light.
<img width="248" alt="Screenshot 2024-02-11 at 23 39 52" src="https://github.com/yelunl/web-app-from-scratch-2324/assets/112821013/a4f48d53-a33f-4987-a553-f44eeaa7ab19">

```css
*:focus-visible {
    outline: solid rgb(229, 255, 0) 0.1rem;
    padding: 0.2rem;
    border-radius: 0.2rem;
    box-shadow: 0.1rem 0.1rem 0.3rem rgb(229, 255, 0), -0.1rem -0.1rem 0.3rem rgb(229, 255, 0), -0.2rem -0.2rem 0.3rem rgb(229, 255, 0), 0.2rem 0.2rem 0.3rem rgb(229, 255, 0),
    -0.2rem 0.2rem 0.3rem rgb(229, 255, 0), 0.2rem -0.2rem 0.3rem rgb(229, 255, 0);
}
```