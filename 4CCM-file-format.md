A "rigdio export" consists of two things: your music files, and the .4ccm file for your team. The rigdio program looks for .4ccm files: these are semicolon-separated value files which contain information on which files to play under which circumstances. Files are looked for in the same directory as the loaded .4ccm file.

As an example, the following is the /m/ .4ccm:

    # team name; optional, must be first non-empty, non-comment line in file
    # if not provided, file name will be used
    name;m
    # default anthem
    anthem;manthem.mp3
    # default goalhorn
    goal;trombe.mp3
    
    # player goalhorns
    Alteisen Riese;alt.mp3;goals >= 2
    Char's Zaku II;char.mp3;goals >= 2
    Shin Getter Robo;getter.mp3;goals >= 2

# Line Structure
Lines are a list of tokens, each separated by a semicolon. Blank lines and lines starting with # are ignored.

The first token in a line is a name: this can be any string, but the strings `anthem`, `goal`, and `victory` are reserved for the team's anthem, default goalhorn, and victory anthem.

The second token in a line is the name of a file present in the folder. Filenames are case-sensitive.

Name and filename are the only required elements of a line. Any further tokens are taken to be conditions: every condition must be true in order for the listed file to be played. Multiple lines can have the same name and/or file, but different conditions. Earlier lines take priority over later ones. For instance, 

    foo;bar.mp3
    foo;barbar.mp3;goals > 4

will *never* play `barbar.mp3`, because even if foo has scored more than 4 goals, the earlier line takes priority. Thus, order your goalhorns by decreasing priority. The correct file is

    foo;barbar.mp3;goals > 4
    foo;bar.mp3

A line can have any number of conditions, and all must be satisfied for the matching song to play. If none of a player's conditions are met, the default goalhorn will be played.

# Conditions
## Goals condition
`goals OP N`, where OP is a comparison operator (`=`, `!=`, `>`, `<`, `>=`, `<=`) and N is any number. If the named player has scored a number of goals satisfying the condition, this will be true.

## Not condition
Putting `not` before a condition will make it only play when that condition would normally forbid it.

## Start condition
`start mm:ss`, where `mm:ss` is a time in minutes and seconds, will start a song at the given time when it is first played.

## Opponent condition
`opponent teamname` will cause this song only to be played when the opposing team is /teamname/.

## Comeback condition
`comeback` takes no arguments, and will cause the song to only be played when the scoring team had fewer goals than the opponent.