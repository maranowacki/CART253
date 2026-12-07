<div align="center">
  <img src="GothicJournal.png" width="800" alt="Journal Banner">
</div>

<br>

<h2 align="center">$\color{black}{\textsf{Final Journal Entry}}$</h2>

<div align="center">

$\color{black}{\small\textsf{I spent the first two weeks brainstorming before writing any real code. I knew I wanted something calm, so I explored ideas for a game with no way to lose and landed on a greenhouse. During this time I chose eight plants, from a cactus to a monstera, each with a different water need, and worked out the main parts of the game: the greenhouse itself, a collection of plants, gardening tools, and a shop. Spending this long on ideas felt slow at the time, but it meant I started building with a clear picture of the game instead of figuring it out as I went.

With the plan set, the third week was mostly building. I made the background and plant images, then set up a canvas that scales to fit any window, with nine dashed spots for plants and a sidebar. Scaling caused my first real problem: once I used translate() and scale(), the mouse no longer matched what was on screen, so I wrote functions to convert window coordinates into game coordinates. Next I built the collection screen and plant placement, then the growth and health system. Each plant uses water every second based on its needs, loses health when it gets thirsty, and grows through three stages when it has enough water and health. That was when the project started to feel alive.

In the last week I added coins and a shop. Players earn coins by caring for plants and letting them grow, then spend them on seedlings. I first gave players 100 coins at the start, but that made the shop pointless, so I removed them. I also replaced the AI-generated icons I had used as placeholders with my own, and made a new background and logo. That made the project feel much more like mine.

Spending half the project brainstorming taught me that planning pays off. Because I already knew what the game needed, the two building weeks moved quickly and I rarely had to undo work. The tradeoff was less time to finish everything. Every plant has a pot property I never used because I planned to let players choose pots, and I kept everything in one long script instead of using classes. Still, the project does what I set out to do. A game doesn't need a way to lose to be worth spending time in.}}$

</div>
