## Signals Tree 

As a starting implementation of the signals we would suggest simple text information - posts and comments, links, etc. The variety of content will increase overtime, but as a most common way of interacting with information currently is text and it’s slowly being displaced by video. So by using text with links, we allow both of them and from there - we can see where it goes. Also we suggest to start with a tree structure to connect the signals, since it seems to be the closest model to natural spread of electric signal through neurons. Such structure would allow for nonlinear growth and branching of signals. And seems to be much better fit than the most common “feed” linear structure. Before we’ll jump into various representations of signals tree, let’s work on definitions for it: 

* grid - overall system implemented as a technical platform to represent the brain.
* neuron - individual contributor = user.
* synapse - neuron one-directional connection measurement unit.
* node - group of neurons (users) connected by synapses.
* stimulus - a root signal of the signals tree = post. Could be a link to any article, video, etc or simply an idea or thought.
* signal - any other signal in response to the stimulus. This would be comments containing any text, links, etc. Potentially strong response signals will act as new stimuluses and branch out in the tree.
* power - neuron strength measurement unit.

And go through the stimulus creation flow:

1. create main content on the stimulus.
2. tag stimulus with content tags, that will be used for the “Clouds” feature (described later). 
3. select the language, that will limit neurons access to this tree of signals (see Problems - Communication) based on their preferences.

That visual representation of this tree is crucial for getting signals to resonate. Even though, representation doesn’t correlate with signal strength directly, it can decrease this strength significantly. That’s why we leave this representation open for evolution, using grid's input. Couple of concepts to start from:

### Visual Representations
 
#### Standard tree comments

Currently most common representation of the tree. Think of any blog with tree comments.

![tree comments](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/tree-comments.jpg)

##### Pros:

* neurons are already familiar with this representation - so it’ll result in a low adoption rate.
* it seems to be the best current solution to represent text data.

##### Cons:

* this doesn't really represent a tree.
* neurons already have tons of behavioral patterns associated with this representation.
 
#### Tree Root

![tree root](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/tree-root.jpg)

##### Pros:

* neurons are also familiar with this representation, but they don’t usually use it for text information
* this at least represents a tree root, so it should be more natural for signal distribution.

##### Cons:

* non trivial task to display text information in such representation. 
* Should be a well thought UX to allow for a natural communication with signals.

#### Complete tree or the Sun

![complete tree](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/full-tree.jpg)

##### Pros:

* it seems to be the closest representation of how the actual tree looks and how we imagine spread of electrical signal through neurons.
* it’s not a commonly used representation of text data, so neurons will be fresh and open-minded about interaction with it = there’s very little psychological patterns that correlate this representation and text information.

##### Cons:

* huge adoption problems.
* no easy UX solutions.
* not natural flow of interaction with text information.

## Star

We have decided to call this feature a “star” even though it represents grid itself. Since we’re already using term grid in many places, we simply wanted to avoid the confusion and enforce the separation of concepts.

So this star is one of the major tools to explore grid and to represent your current state in it. It represents all of your connected neurons and types of connections between them shown in different colors (those types will be explained later).

Also since we consider it a major tool to interact with grid - we want to put it on a main page and allocate a significant amount of space for it there.

![star](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/star.jpg)

* Red (i didn’t have a red marked so they are pink) - they represent a node on this sketch. All neurons are connected to each other. They have strong or weak connections but they are bounded by the same signals. As an example we can use group of people that are interested in the similar field of study and helping each other to explore it.
* Yellow - singular connections, that don’t necessarily create a node, but already resonate with you or other neurons in your grid on a certain signals. 
* Green - those are connections of your connected neurons, simplest analogy “friends of friends” on facebook. This concept was abused in current social networks and makes a lot of people defensive, but it’s a powerful tool for exploration of new information, if you’re lacking the input.
* Light Blue - those are neurons that are trying to build synapses with you. Again can be used for exploration purposes and expanding your grid.

There’s some more additional notes on a star structure:

* strength of synapse is represented by the boldness of the connection line
* all Light Blue neurons should have outgoing connections displayed without showing connected neurons. So you wouldn’t be overwhelmed with information, but you’d still see their potential.
* you can obviously be a part of multiple nodes. So on a Star you would be represented as a connection point of multiple nodes.

## Clouds

“Star” feature allows to explore grid through resonating neurons. “Clouds” is designed to provide exploration through resonating signals. Signals will be tagged as it was described above. Grid will use those tags to build the clouds (implementation is a simple tag cloud system). 

![cloud](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/clouds.jpg)

Interaction flow: 

![cloud to tree flow](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/cloud2tree-flow.jpg)

* cloud name = tag + number of new signals on this tag
* tap on the cloud => the list of stimuluses ordered by the amount of signals on this stimulus
* tap on stimulus in the list of stimuluses => move to the tree of signals.

## Notifications

As another most common way of exploration, grid will use activity notification feed as it’s used on most of current social networks. This feed will be limited to notification on signals where this neuron was actively participating, to encourage other ways of exploration described above.

## Library

As grid will generate more and more data, we should enable simple indexing of content and allow neurons to use index data search as another way of exploration (implementation: any existing search engine). Also it can be used to attract interest to grids signals from the outside (allow google to index grid). 

## Synapses

Neurons will build synapses by resonating with other signals (implementation: think of a simple “like” button, but called “resonate”). When you resonate on a signal, you build a new synapse with its creator. Depending on a strength of the signal different amount of synapses will be built:

Synapse is one-directional. When neuron resonates with a signal: it creates a synapse to a neurons which generated this signal (it’ll see more signals from this neuron) and gives a creator strength to generate new signals. This will encourage creation of high-quality signals by neurons, because they would need to gain strength to generate new signals.

Also any signal will automatically resonate with a signal that triggered it. That will encourage neurons to post only meaningful useful content, because no one wants to resonate with useless signals.

This way neuron will build its own neurons net represented in a Star and gain neuron strength (see Regulation).

## Regulation

We want to develop grid as an independent organism, that’s why, as one of the core abilities, it should learn how to self-regulate. With any regulation process - first we should understand what should be a target of this regulation. Lets go through the main components of grid: neurons, signals, nodes and grid itself. 

* Nodes regulation! Node represents group of connected neurons, so to regulate it - we should regulate neurons ability to create synapses. How are synapses created? - Through resonating signals between neurons. So it seems that to regulate the node - we should regulate signals of individual neurons in this node. 
* What about signals regulation? - To answer this question, let’s ask ourselves another one: Do singlas exist on their own? - No, they are produced by neurons. So to regulate signals, we’ll have to regulate neurons ability to produce them.
* Neurons regulation. The only ability of neuron in the system is to produce signals and we already identified this one. So what measures this ability? - the strength of neuron. It means that we would have to measure the strength of neuron and teach grid to regulate this ability.
* Grid regulation. We already discussed all the parts of grid and figured out how to regulate them. The only parameter of the overall system that comes to mind and remains untouched for now is capacity of the overall system. How do we measure capacity of grid? - it seems that the natural answer would be - by the amount of neurons in grid.

So we identified two major regulation parameters of the system: strength and amount of neurons. As we stated before, we want grid to become an auto-regulated system eventually. So since the only active part of grid are neurons - they should regulate those parameters. Since neurons aren’t able to critically judge their own strength - other neurons will do that for them, by building synapses. Synapses become a natural measurement unit of neuron strength in grid (see Synapse section).

Are strength and amount on neurons dependent or can they regulate each other? - Yes, we can make amount a linear function of strength and allow neurons to add other neurons to grid when they reach a certain level of strength(see Onboarding section).

So it brings us to a relatively simple math model, described below.

#### Math model

We know that neuron can:

* generate synapses + and give power to other neurons through resonation.
* generate signals, stimuluses, new neurons.

Lets define impacts of those  actions:

* most simple actions: generate signal, synapse or give power. 
   * Lets assume those have equal impacts. (?)
* generating stimulus is stronger than previous.
* creating new neuron is the strongest.

Can we describe this with a simple math function? - Yes, Lets pick degree function N^M. Then all we need is to decide on is the base number N. 

We propose to start with exp base equal to 3 (even though 3.14 or 1.62 look delicious). Then there is a function:

![regulation func](https://s3-us-west-1.amazonaws.com/romanof.grid.wiki.images/regulation-func.jpg)

* singal:
   * you build 1 synapse, when you resonate on a signal.
   * you give 1 power to creator of signal, when you resonate with it.
   * you use 1 power to generate a signal.
* stimulus:
   * you build 3 synapses, when you resonate on a stimulus.
   * you give 3 power to creator of stimulus, when you resonate with it.
   * you use 3 power to generate a stimulus.
* you use 9 synapses to invite new neuron.

So currently problem of regulation of the hole grid is simplified to regulating a single base number - N, and potentially changing the math function.

Also we will give 1 free signal per day to a neuron that didn’t build any synapses to allow its growth and prevent “dead” neurons (?).

## Neurons

We want to encourage selfishness and altruism in our contributors. Basically we want to develop their desire to act for the greater good and develop themselves as a part of this process. Here’s some details that will help to achieve that:

* nicknames instead of real names - gives uniqueness, but any personal pressure (you don’t know, if you’re talking to John Jones or Elon Musk). That gives you certain freedom and allows to concentrate on signals instead of neurons themselves. We may even consider actually displaying physical ID’s instead of nicknames.
* no images or profile pictures. We may consider simple icons to identify gender, age, etc. Or simply a neuron icon.
* we may allow links to personal information in profiles, if you really want to know who are you talking to. (?)

## Onboarding

Grid as a system should mimic living organism. So as any newly born organism, it’ll require certain time to grow and mature. That’s why onboarding new neurons to grid should increase gradually according to its development process. 

To start this process, we would suggest, an injection of an arbitrary number of neurons (lets say 100). Those neurons will have ability to invite new neurons, but they would have to reach a certain rating (described in a Ratings section) before they’ll be able to actually execute this ability. Registration implementation will be as simple as “closed registration by invite only”.
 
That will allow us to generate a natural flow of neurons into grid. And in the same time, give ability to regulate this flow through neuron ratings. Those ratings will affect the amount and frequency of invites. We’ll regulate them manually at the beginning based on grid behavior and development, but we would start tracking those regulation parameters and automating this process from the beginning. The goal would be to reach self-regulated system at some point, so grid about be able to decide how many neurons it can onboard at the given time.

Also lets go the onboarding flow itself:

* potential neuron gets an invitation email. This email should provide as much information as possible about the concept of grid and explain how it works, before neuron will go to grid.
* neuron opens grid application and does one click sign up with any social account. Even though we may not use or display this information at the beginning, we want to track it anyways for future flexibility. 
* neuron subscribes to languages that he wants to follow. We’ll try to enforce single language content as much as we can (by auto selecting english, etc), but we have to maintain a freedom of choice. This implementation leads to grid segmentation and is one of the major problems we currently have(see Problems - Communication).
* neuron will select grid skin. (?)
* neuron gets a certain rating and weak synapse with the neurons that invited it and start exploring grid.

Grid will start with processing only text signals, but it’ll have to extend to all types of data pretty soon. That bring a problem of unified access and representation of this data (More in Problems - Safe storage).