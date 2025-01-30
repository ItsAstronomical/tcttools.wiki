# Seek Advice 

Created by Nina, the Seek Advice button is a tool meant to provide specific advice to certain questions, being a tool that can be used for a variety of purposes - not just for a direct assist in gameplay, but also to provide more lore, worldbuilding, and character development.

This tool was meant for 1956 Red and 1952 Blue, two mods that unfortunately got cancelled. Thankfully, the code to this feature is not lost, and is now public.

[You can find the code to do this right here!](https://github.com/ItsAstronomical/tcttools/blob/main/Custom%20Functions%20and%20Buttons/Seek%20Advice.js)

![Sorry, 1952Blue isn't releasing - this is just a beta image.](https://github.com/ItsAstronomical/tcttools/blob/main/images/advice.png?raw=true)

## How It Works

1. Creating a "Seek Advice" button and placing it near the Continue and Latest Polls/Electoral Map buttons.
2. Checks for the data in `campaignTrail_temp.advisors`, which creates the people that gives advice and `campaignTrail_temp.advice`, which holds all the possible text they can give as advice.
3. Bringing up a menu that displays certain HTML blocks specified in ``function openHeadquarter()``.
4. Displaying said code above the main game screen.

## Installation and Setup

First, you'll need to place the code linked above at the bottom of your Code 2. From there, setup should be easy. You'll find `campaignTrail_temp.advisors` and `campaignTrail_temp.advice`. You'll define the name and image urls to your four advisors in `campaignTrail_temp.advisors`, then define their advice text to each question in `campaignTrail_temp.advice`.

However, you need to make sure all the `question_pk` that are called upon correlate to actual question PKs in your code 2. Otherwise, the button won't load. If you call for Question 327 and it doesn't exist, that wouldn't make much sense, now would it? In any case, I'll define each aspect of the code, and then share a sample from the function so you can read and digest it on its own.

### Definitions

`campaignTrail_temp.advisors` - The four (or less) possible characters that you want to give advice.

- `pk` - ID number. For example, 5000
- `name` - Sets the character's name
- `picture` - Link to the image used. Must be a direct URL. 

`campaignTrail_temp.advice` - Holds all the text you wish to use. 

- `advisor_pk` - Sets which advisor you want the text to appear for. So for example, 5000 would cause it to appear for Advisor 1
- `question_pk` - Chooses which question the advice will appear on. Again, said question must exist or it will break.
- `advice` - Sets the text that will be shown.


```js

campaignTrail_temp.advisors = [{
    pk: 5000,
    name: "Advisor 1",
    picture: "https://i.ibb.co/hXhZxnS/Schmidt-cropped.jpg"
},
{
    pk: 5001,
    name: "Advisor 2",
    picture: "https://i.ibb.co/hXhZxnS/Schmidt-cropped.jpg"
},
{
    pk: 5002,
    name: "Boring Advisor",
    picture: "https://i.ibb.co/hXhZxnS/Schmidt-cropped.jpg"
},
{
    pk: 5003,
    name: "Cool Advisor",
    picture: "https://i.ibb.co/hXhZxnS/Schmidt-cropped.jpg"
},
]
campaignTrail_temp.advice = [{
    advisor_pk: 5000,
    question_pk: 327,
    advice: "Do this!"
},
{
    advisor_pk: 5001,
    question_pk: 327,
    advice: "Do that!"
},
{
    advisor_pk: 5002,
    question_pk: 327,
    advice: "Nooo!"
},
{
    advisor_pk: 5003,
    question_pk: 327,
    advice: "Yes!"
},
{
    advisor_pk: 5000,
    question_pk: 328,
    advice: "This is a rather long piece of advice, I really hope it fits into the box and doesn't cause any overflow or lead to scrollbars to appear or anything like that"
},
{
    advisor_pk: 5001,
    question_pk: 328,
    advice: "I concur"
},
{
    advisor_pk: 5002,
    question_pk: 328,
    advice: ""
},
{
    advisor_pk: 5003,
    question_pk: 328,
    advice: "<i>This is italic</i><b>This is bold</b>"
},
]

```

And that should be all you need to set this feature up! I don't have documentation for it, but you can modify the HTML as much as needed to make it look different. You could probably do more advisors if needed, but you'd want to set it up to look nice.