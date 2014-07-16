This documentation contains very in-depth explanation of Sushi's inner workings, reasoning behind some of the design decisions and detailed description of command-line arguments.

The general algorithm is very simple:

1. Sushi prepares everything it needs during the [demuxing][1] stage
2. Shifts for all events are calculated based on [audio search][2]
3. Some [postprocessing][3] is applied to cover possible audio search errors

You can also check out some [usage examples][4] and read about [common errors][5].


  [1]: https://github.com/tp7/Sushi/wiki/Demuxing
  [2]: https://github.com/tp7/Sushi/wiki/Audio-search
  [3]: https://github.com/tp7/Sushi/wiki/Shift-postprocessing
  [4]: https://github.com/tp7/Sushi/wiki/Examples
  [5]: https://github.com/tp7/Sushi/wiki/Common-errors