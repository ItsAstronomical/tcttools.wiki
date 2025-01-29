# End of History VP System

On Wofford's side of **The End of History - 1996**, your shortlist of possible running mates is determined by all the possible options in the Democratic Primary.

[You can find the code to do this right here!](https://github.com/ItsAstronomical/tcttools/blob/main/VP%20Codes/EOH%20Wofford%20VP%20System.js)

In order to do this, make sure you create all the possible running mates in your Code 1. Keep in mind that the file above will be copied and pasted across both your Code 1 and Code 2 - more instructions will be in the code itself.

## How It Works

The way this works is by doing the following

1. Autoskips the running mate selection screen in Code 1
2. Creates Different variables for each running mate

```js
var heflin = 0;
var richards = 0;
var daschle = 0;
var hamilton = 0;
var baucus = 0;
var pell = 0;
var feingold = 0;
ans = campaignTrail_temp.player_answers[campaignTrail_temp.player_answers.length - 1]
```

3. Uses CYOA to increase the variables for each possible running mate if you appeal to them

```js
if(ans == 5141){
    baucus += 1;
    feingold += 1;          
  }
```
4. Does a check after the end of the primaries - if you have a high enough score, it inserts a new variable for the candidate/running mate combo
```js
if((ans == 5155 || ans == 5156 ) && richards >= 2){
    ctsAchievement("'That Woman'");
    console.log("Richards, 211");  
    campaignTrail_temp.running_mate_json.push({
      "model":"campaign_trail.running_mate",
      "pk": 1,
      "fields" : {
          "candidate": 201,
          "running_mate": 211
       }
   }
  )
}
```
5. Summons the VP selector with `window.setTimeout(e.vpSwitcher, 20)`
<img src="https://github.com/ItsAstronomical/tcttools/blob/main/images/shortlist.png?raw=true" width="600">

## Installation

Everything will be in your Code 2, but make sure to put `var changeGameDisp` and `e.vpSwitcher` outside of the `cyoAdventure` function (which again, you'll only need one of. Define all the variables for the VP, set the conditions for increasing their score, create the code to add them to the list, and viola! 

