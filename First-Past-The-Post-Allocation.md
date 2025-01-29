# First Past The Post Allocation

As seen in 2024a United Kingdom (my April Fools mod from 2020), rather than creating a large map and 650 states worth of Parliament seats, a system to proportionally allocate electoral votes (or, in this case, seats) was deployed, which attempts to recreate First Past The Post. Of course, it's not a perfect system - it's rather poor with handling Lib Dems or Reform UK.

This was made by AeronauticBlueberry, who you should credit if you wish to use this feature. I am simply preserving and documenting this system.

[You can find the code to do this right here!](https://github.com/ItsAstronomical/tcttools/blob/main/Electoral%20Allocation/First%20Past%20The%20Post%20Allocation.js)

<img src="https://github.com/ItsAstronomical/tcttools/blob/main/images/fptp.png?raw=true" width="700">

## How It Works

1. Builds a system for allocation in `distributeSeatsUK`.
2. Finds a threshold of the vote required to gain a share of the seats (In 2024a UK, it ranged from 5-12% of the vote needed, depending on the state).
3. Determines which seats are guaranteed for certain parties (This is used for stuff like the Speaker's seat, and a couple Liberal Democrats in the South of England.
4. Activated upon `distributeSeatsUK();` being loaded in the `endingPicker` function.

## Installation

To install, place this code towards the bottom of your Code 2 (but not below the ending-related functions). Then, at the top of the `endingPicker` function, you'll need to activate the code via `distributeSeatsUK();`. 

There's two helper functions, which I will also document here - `get_state_threshold`, and `get_guarenteed_seats`.

#### `get_state_threshold`

`get_state_threshold` defines the percentage of the vote needed to begin handing out electoral votes (in 2024UK they're treated as seats). You can set this across the board, or fine-tune this for specific states. This ranges between 0-100, represented by 0.0 - 1.0. An example of this would be `if (state == 20691) {return 0.1} // North West England`, which basically says "If the state is 20691 (the PK defined in `campaignTrail_temp.states_json`), then the threshold required to recieve electoral votes is 10%. I don't really have an exact number for _what_ exactly these thresholds should be. My main advice is it's something you'll have to play around

```js

    function get_state_threshold(state) {
        // input: state id of current state
        // output: float between 0.0 and 1.0, determining the minimum
        // percent to pass the states' threshold
        //if (state == 475) {return 0.1}
        //if (state == 460) {return 0}

        if (state == 20681) {return 0.099} // North East England
        if (state == 20691) {return 0.1} // North West England
        if (state == 20701) {return 0.11} // Yorkshire
        if (state == 20711) {return 0.11} // East Midlands
        if (state == 20721) {return 0.11} // West Midlands
        if (state == 20731) {return 0.11} // East of England
        if (state == 20741) {return 0.12} // London
        if (state == 20751) {return 0.12} // South East
        if (state == 20761) {return 0.12} // South West
        if (state == 20771) {return 0.11} // Wales
        if (state == 20781) {return 0.09} // Scotland
        if (state == 20791) {return 0.05} // Northern Ireland
        return 0;
    }

```

#### `get_guarenteed_seats`

`get_guarenteed_seats` helps designate certain electoral votes that will be handed out to said party no matter what. This is very useful for certain situations, like how the Speaker of the House of Commons in Britain runs virtually unopposed in a sole seat, but won't be getting enough votes to make the threshold. Alternatively, you can use this to help certain candidates/parties that have very uneven allocation of votes largely set in certain seats. For example, `(state == 20761 && c == 202) {return 5}` states that "If the state is 20761, and the candidate is 202 (Liberal Democrats), the system will give them 5 seats in said state no matter what. 

```js

    function get_guarenteed_seats(state, c) {
        // input: state id and candidate id
        // output: int, number of seats c is guarenteed in state
        //if (state == 466 && c == 80) {return 2}
        //if (state == 460 && c == 80) {return 20}
        if (state == 20691 && c == 210) {return 1}
        if (state == 20751 && c == 209) {return 1}
        if (state == 20691 && c == 202) {return 2}
        // Northern Ireland
        if (state == 20791 && c == 204) {return 4}
        if (state == 20791 && c == 205) {return 4}
        if (state == 20791 && c == 207) {return 2}
        // Lib Dems in South of England
        if (state == 20761 && c == 202) {return 5}
        if (state == 20751 && c == 202) {return 6}
        return 0;
    }

```

That should be all you need to set this system up. Enjoy!