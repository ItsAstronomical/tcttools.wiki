# Variable Headquarters

Using Nina's "Seek Advice" function meant for 1956 Red/1952 Blue, I've put together a simple screen that can be used to display a variety of information to the player. It can be as simple or as dynamic as needed.

Looking for a demo? Play 1912: The Men in the Arena or The End of History: 1996 on New Campaign Trail or Campaign Trail Showcase to see this tool in action!

[You can find the code to do this right here!](https://github.com/ItsAstronomical/tcttools/blob/main/Custom%20Functions%20and%20Buttons/Variable%20Headquarters.js)

![](https://preview.redd.it/introducing-the-variable-headquarters-modding-feature-by-v0-akvi9icgohee1.gif?width=800&auto=webp&s=ae46cca3899a8fa7ecfb6c2afa76fee66d47aa97)

The beauty of it is that it can be as simple or as dynamic as you wish. So long as you can make them fit, there's no hard limit to the amount of variables or other things that can be displayed. It's also (probably) possible to make this have multiple pages or a scrollbar, but I don't have anything like that created.

## How It Works

This feature works by

1. Creating a "Campaign Data" button and placing it near the Continue and Latest Polls/Electoral Map buttons
2. Bringing up a menu that displays certain HTML blocks specified in ``function openHeadquarter()``
3. Displaying said code above the main game screen


## Installation

What you'll need to do is place the code for the function (which is linked above) within your Code 2. From there, you'll then look for this section of the code

```js
    // Create Bulk of the Text
    // Duplicate this section to add more lines of text. Make sure to change the variable name "a" to something else. In this case, I changed it to "b".
    let a = document.createElement('p');
    a.textContent = 'Your success rate in the lead up to the 1912 Democratic Convention is ' + primary + '.'; // This is the text that will be displayed. You can change this to whatever you want. ' + function + ' will display the number from the function.
    // a.style.flexGrow = '0.1';  // Make h3 take up the maximum space available
    a.style.color = 'black'; // Can be used to change the color of the text
    a.style.margin = '8px'; // Can be used to change the space in between the text. Useful if you have a lot of functions.
    hqDiv.appendChild(a);

    let b = document.createElement('p');
    b.textContent = '' + bliss + ' opponents have been attacked during the course of the Democratic Primary.';
    // b.style.flexGrow = '0.1';  // Make h3 take up the maximum space available
    b.style.color = 'black';
    b.style.margin = '8px';
    hqDiv.appendChild(b);`
```

`' + var + '` is used to display the output of whatever variable you designate - in this example, `' + primary + '` and `' + bliss + '` are both displayed, which defaults to 0. You'll need to make sure that whatever variables are called upon here are defined at an earlier point in your code 2 - for example `var bliss = 0;`. Otherwise, it'll be looking for a variable that doesn't exist and will freak out. If you want to display more lines of text, you'll want to duplicate one of the above sections of code, making sure to change the letter (as I did a, followed by b). 

From here, you can change the order you want objects to be displayed. If you want the image to be above, then move that block of code above the text's code. You can place the back button at the bottom by moving the block of code that creates the button below the text's code. If you have some good HTML knowledge, you could make something far fancier with this as a base.

One more thing - if you want the function to display text rather than number, just create a new variable that's affected by the main variable's number. There's an example in the code, which I will show here.

```js
    Leaving this in here: instead of having the functions in the text, if you want, you can have the text change based on the number from the function, like so. You'll need to create a secondary function to hold the text, and then call that function in the text. - Astro

    if (policyForeign < -3) {
        fpScore = 'isolationist.'
    }
    if (policyForeign > -3 && policyForeign < 3) {
    fpScore = 'balanced.'
    }
    if (policyForeign > 3) {
         fpScore = 'hawkish.'
    }
```

You'll need to create said variable ahead of time, similar to `var bliss = 0;`. So for example `var fpscore = balanced;`. 

With that said, all of the information you need to use this tool should be here!

