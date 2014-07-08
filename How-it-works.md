One day this page will contain detailed explanation on how Sushi works.

#### Terminology

* Event - single subtitle line with its start/end time.
* Chapter group - single chapter or automatically detected group, e.g. "opening", "part A", "part B" and so on.
* Search group - a number of events grouped together, e.g. 100 lines of fbf typesetting.


#### Keyframes correction and snapping
Keyframe processing is the only step in Sushi that can change lines duration. It works when both `--src-keyframes` and `--dst-keyframes` are provided, the script can get the FPS of both files (either extracting the timecodes automatically or using the `--dst-fps`, `--src-fps`, `--src-timecodes` and `--dst-timecodes` arguments) and `--max-kf-distance` is positive.

Sushi can make these keyframes automatically using [SCXvid-standalone](https://github.com/soyokaze/SCXvid-standalone/releases) app. There are two special values for keyframes arguments: `--dst-keyframes auto` will first try to find keyframes already made by sushi and if found - use them (even if they don't match the video!), otherwise make keyframes as usual. `--dst-keyframes make` will ignore the search step and will always re-create the keyframes. Default value is not provided, you probably want to set it to `auto` yourself.

There are two algorithms: keyframe _correction_ and keyframe _snapping_. You can control which of them are performed using the `--kf-mode` argument. Default value of `all` means that both are used.

Do note that the goal of keyframe processing is to make the script look like the source and _not_ to improve keyframe snapping. This is done by taking into account the distance between source events and corresponding keyframes. For example, if the event was 2 frames away from the closest keyframe in the source, it will also be 2 frames away in the output (if everything goes well).

##### Keyframe correction
The first pass is keyframe correction, or shifting. On this step sushi calculates distance of every search group to the nearest keyframes which are no farther than `--max-kf-distance` from start/end time. These distances are then (linearly) interpolated across all search groups.

After the interpolation each group has two correction shifts - one at the start time and one at the end. If the group contains a single event, both shifts are applied as is, possibly changing the event duration. If the group contains multiple events, the closest-to-mean-shift-across-all-events shift is applied. Sushi will warn you if any typesetting groups have different shifts at start/end points because it usually means they're broken.

This step might introduce unwanted effects like disappearing lead-ins or lead to worse timing in general, but it's vital when there's some audio synchronization problems, different framerate issues etc. This step is enabled using the `--kf-mode shift` argument.

##### Keyframe snapping

Works exactly like you'd expect it to. If start/end time is closer than `--max-kf-distance` to the nearest keyframe, it gets snapped to that keyframe. Search groups with more than one event are not snapped. 

This step is enabled using the `--kf-mode snap` argument.