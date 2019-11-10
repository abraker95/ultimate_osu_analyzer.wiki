This tutorial lists all the built-in functions available in the Embedded console.

***
## Basic functions/variables

`open_beatmap(beatmap_filepath)` - Opens and loads specified beatmap file

`load_beatmap(beatmap_data)` - Loads provided beatmap data

`open_replay(replay_filepath)` - Opens and loads specified replay file

`load_beatmap(replay_data)` - Loads provided replay data

`get_beatmap()` - Returns a beatmap object of the currently loaded beatmap

`get_replays()` - Returns a list of data for currently loaded replays

`add_layer_2d_data(name, data_2d)` - Creates a scatter plot layer named `name` over the map view

`add_graph_2d_data(name, data_2d, temporal, plot_type)` - Creates a graph for data in the graph tab

`timeline` - Access to the timeline gui object

## CmdUtils

## CmdOsu

## CmdOnline

## StdMapData

`StdMapData.get_aimpoint_data(std_hitobject)` - Converts beatmap data into raw aimpoint data. Format of the data is the following numpy array structure:
```
[
    [ 
        [ time, pos ],
        [ time, pos ],
        ... N score points
    ],
    [ 
        [ time, pos ],
        [ time, pos ],
        ...  N score points
    ],
    ... N hitobjects
]
```

## StdMapMetrics

## StdReplayData

## StdReplayMetrics

## StdScoreData

## StdScoreMetrics

## ManiaMapData

## ManiaMapMetrics

## ManiaReplayData

## ManiaScoreData