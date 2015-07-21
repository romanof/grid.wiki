### Communication

We recognize from the very beginning that communication is an issue of current grid implementation. Multi-language approach will lead to segmentation of neurons that will not interact unless they decide to follow all languages. Even though we can use UX tools to maximize usage of single language(English), there will still be a major segmentation and break-down(East-West, chinese vs english).

### Safe storage

Paranoia part: For the data storage will use one of the known cloud DBs with multiple replicas, but still doesn’t seem safe enough. Maybe it’s just a lack of writer’s knowledge on this subject, but it seems reasonable to use some distributed persistent storage, that i simply don’t know of.

Problem part: Signals could be different types of data (video, audio, text, etc). We’ll start simple with only text signals, but we should start thinking about allowing and processing all types of signals in a unified way.