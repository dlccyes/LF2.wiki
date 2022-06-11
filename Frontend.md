## Choosing Vue

Originally, I wrote the frontend in vanialla HTML/Javascript + jQuery, with the help of Flask's template. It didn't take too much time as I already have some experience in jQuery as well as Laravel & Django, which provide similar mechanisms to Flask's template. But then, I decided to use this project as an oppurtunity to finally learn a modern frontend framework/library. 

There are 3 main options, React, Angular and Vue. I've tried React before and didn't quite like it, and many people seem to hate Angular, so Vue was my pick.

## Learning Vue

I've learned a very tiny bit of React before, and I'd say Vue is much easier to pick up. I'm not familiar with React enough to give a valid criticism, but I hate JSX with all of my heart. To me, the syntax and the mechanism of Vue is much more intuitive. Probably the reason why Vue is the most starred Github project?

### Routing

The routing part confused me the most. It took me some time to realize that SPA really did mean single page application, and the so called "routing" is really just an approximation.

### State management

I use Pinia, the successor of Vuex, for state management. I didn't use it to the full extent, but only to store maintain global variables.

## Integrating Vue with Flask

I;ve thought of deploying the frontend and the backend separately, but I end up merging them for convenience. In Flask, I route the root `/` to Vue's compiled `dist/index.html`, which is built during deployment, and let Vue handle the rest of the routing.