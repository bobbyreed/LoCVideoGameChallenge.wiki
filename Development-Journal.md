# Development Journal
## Getting Started
### 6/29 - Researching narratives using LoC Research Guides
1. Researched possible narratives using the resource list provided in the challenge. I found gold when I pulled up the LoC research guides. From there I narrowed down by possible narratives inspired by:
2. An Act Establishing Yellowstone National Park
3. Airmail: Topics in Chronicling America
4. Alaska Purchase Treaty: Primary Documents in American History
5. Eight Hour Day (1916): Topics in Chronicling America
6. Golden Flyer Suffragettes: Topics in Chronicling America
7. Louisiana Purchase: Primary Documents in American History
8. Yo Soy (I am): The Historical Trajectory of Language in Puerto Rico

I particularly like Yellowstone and the Golden Flyer on first glance, so I tried to work from the guide to develop a map of requirements for translating these resources into a game that focuses on learning outcomes. With my background in lit, it is no surprise that I’m hoping to find resonant human stories to encourage the retention of learning outcomes. 

### 7/9 - Getting acquainted with NueDeck and scoping the first campaign

Deciding right now between Yellowstone and Golden flyer as the first one. I’m more excited about the potential of Golden Flyer and therefore keep thinking of it more, but think I want to save it for the sophomore effort. This will allow me to work out most of the kinks in the Yellowstone campaign. Yellowstone, it is.

Walked around NueDeck for a bit and built some scenes from the template. 

### 7/15 - Regular work will finally begin. 

Got stuff worked out with childcare to ensure I'll be able to work on this for a couple of hours each weekend. I hope to include an update here as part of that. Anyways, I'm starting out by diving into NueDeck further and figuring out all the scene connections I need to make for the Yellowstone and Golden Flyer Scenes. So far I've had to:
* Update SceneChanger Class to add data for new scenes
* Update SceneData Class to include scene numbers for new scenes **This will have to match the scene index. Check this if scenes aren't loading as expected**

Held my breath when I hit the play button. I am so impressed with the creator of NueDeck. It's written so cleanly that my hacky self can even make stuff work with it. 

Next, I started looking for how I would replicate the template work I did with the maps with the combat scenes. It was really the exact same process of updating SceneChanger to add in new functions for the new scenes and making sure their scene index lined up with the ints in SceneData. 

The next part is intimidating me. I'm gonna have to replicate the combat, card, and deck building feature. I need to have separate instances that function independently depending on which campaign is being run. After a bit of looking into, I don't think that approach will work without completing rebuilding the system. Instead, I'm thinking that all the campaigns will need to have a common card list. What "actions" would be common between the pioneers that founded yellowstone and the ferocious americans that travelled the US advocating for women's rights?
* Traveling
* Advocating/Persuading
* Listening/Perceiving
* Read
* Eat

...This list doesn't feel promising. I mean I could see putting it in, but I can't see it being a fun game. What hurdles would be in the way? Let's do this one by one then look for common:
#### Yellowstone Campaign Obstacle/Enemies
Obstacle Enemy (Encounter)
* Angry Trappers (Jim Bridger)
* Wolves (Colter)
* Park Ranger [whoever it was that gives permission to go to Yellowstone] (Warren Angus Ferris: Tourist)
* Kids around a campfire (Spreading the word and legend of Yellowstone; historians Lee Whittlesey and Paul Schullery)

#### Figured it out!
I will be able to use the "Rarity" property in the card editor to build layers for the different campaigns. Tested it and it works.

#### Next steps
* Figure out how to determine what rarity of cards are selected in the rewards
* figure out how to determine the starter hand (hopefully this can be set by encounter)
* Start developing needed asset list(maybe use project function? issues?)

## Laying the groundwork
### 7/22/23 - Something proof-like is in the pudding...

Starting off by diving into the [issues](https://github.com/bobbyreed/LoCVideoGameChallenge/issues/1) left from last time. They are preventing the creation of additional cards.

#### Going with functional; or I'm not letting perfection paralyze me

I did not figure out how to get rid of the errors or really the root. One set of the errors come from Unity and I can't trace the cause. The other is -- I think -- coming from duplicating the script structures in my 7/15 session. What I did figure out, however, is a workaround (queue fanfare). From here `Assets/Plug-Ins/NueGames/NueDeck/Data/Cards/' I can duplicate the prefabs to make shells. I edit each prefeb directly or pull them up -- once cloned -- in the card editor.

