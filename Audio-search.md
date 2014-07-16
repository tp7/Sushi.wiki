Audio search is the main part of Sushi processing. 

Internally all search is performed on downsampled mono WAV streams, using either unsigned 8-bit samples (`--sample-type uint8`, enabled by default) or 32-bit float samples (`--sample-type float32`). Downsampled rate can also be configured using the `--sample-rate` argument, 12kHz (12000) by default. Using downsample rate larger than the original sampling rate results in undefined behaviour. 

In general increasing sampling rate leads to better searching but noticeably worse performance. You probably want to set it to 24000 if your script has a lot of short lines. Changing sample type to float can improve precision in theory but I've never seen it being useful in practice.

The following types of events are ignored during the search:

1. All comments
2. Events that end after the source audio ends (`(start_time + duration/2) > audio_duration`)
3. Events with zero duration (`start_time == end_time`)
4. Events with start/end time identical to some other event (e.g. multiple layers of typesetting)

All these events get *linked* to some events nearby and inherit the shift from them. 

Moreover, the search is not performed on the events themselves - instead Sushi creates so-called *search groups*. This is mostly required for typesetting and very short lines. Unlike regular events where the corresponding audio segment has some distinct features (someone is talking), typesetting events and short lines might be too small to get any reasonable result from the audio. Therefore Sushi tries to merge these events together. A group of merged events is called a *search group*.

As most other things in Sushi, events merging is configurable. Using the `--max-ts-duration` argument you can set the maximum duration of the line to be considered for merging, and using `--max-ts-distance` argument - the maximum distance between considered events. Two events are merged into a search group if and only if both of them have duration less than the `--max-ts-duration`, the distance between them is less than the `--max-ts-distance` and both of them fall in the same chapter group.

Not all search groups make it to the actual search. For every group Sushi checks if there's another group that is a superset of the current one. For example, if one group starts at `05:15` and ends at `05:30` and there's also a group with times `05:00-05:45`, all events in the smaller group will be linked to the larger one and only the latter group will be used in to calculate shifts.

The actual audio search for every event is performed in two steps: small and large windows. First, Sushi checks if it can find a closely matched audio sample in a smaller window (currently 1.5 seconds in both directions, 3.0 seconds total). Closely matched means that the result shift is no more than 0.01 seconds different from the shift of the previously processed event. If it's not close enough, Sushi will perform the full search on the larger window, controlled by the `--window` argument (10 seconds in both directions by default, 20 total). 

Do note that both windows are calculated *from the last event shift point*. For example, if the current event starts at `05:30` and the last event was shifted back by 10 seconds, the actual range for the smaller window will be `05:18.5-05:21.5` and `05:10`-`05:30` for the larger window. This makes a lot of sense because every `x+1` event is more likely to be closer to the `x` than it is to the source event. But it means there's no way to control the actual maximum shift Sushi can produce in the output stream but `--window` is a reasonably close approximation to that. This also limits Sushi error recovery ability - after a few "broken" events Sushi might get to the point where it won't be able to return back to the normal shift, resulting in every single event till the end of the stream breaking. Thankfully, this doesn't happen often. 