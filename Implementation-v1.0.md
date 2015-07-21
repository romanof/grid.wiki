# Signals Tree 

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

## Visual Representations
 
### Standard tree comments

Currently most common representation of the tree. Think of any blog with tree comments.

![tree comments](https://www.dropbox.com/s/pjmfag1ui488t2e/IMG_1637.JPG?dl=0)

#### Pros:

* neurons are already familiar with this representation - so it’ll result in a low adoption rate.
* it seems to be the best current solution to represent text data.

#### Cons:

* this doesn't really represent a tree.
* neurons already have tons of behavioral patterns associated with this representation.
 
### Tree Root

#### Pros:

* neurons are also familiar with this representation, but they don’t usually use it for text information
* this at least represents a tree root, so it should be more natural for signal distribution.

#### Cons:

* non trivial task to display text information in such representation. 
* Should be a well thought UX to allow for a natural communication with signals.

### Complete tree or the Sun

#### Pros:

* it seems to be the closest representation of how the actual tree looks and how we imagine spread of electrical signal through neurons.
* it’s not a commonly used representation of text data, so neurons will be fresh and open-minded about interaction with it = there’s very little psychological patterns that correlate this representation and text information.

#### Cons:

* huge adoption problems.
* no easy UX solutions.
* not natural flow of interaction with text information.
