The Syntax of the Song-Format is very easy and designed to present a lightweight way of saving song lyrics in a text file. It is supposed to enable editing directly from a text editor without any different tools.

# General Structure
Generally, a song file consists of stanzas, seperated by two line breaks. One line break will be treated as a line break inside a verse. For example, an implementation of the song "Amazing Grace" would look like this (save it under _Amazing Grace.song_ to give the song title as well): 

    Amazing grace, how sweet the sound`
    That saved a wretch like me`
    I once was lost, but now I am found`
    Was blind, but now I see`
    
    'Twas grace that taught my heart to fear`
    And grace my fears relieved`
    How precious did that grace appear`
    The hour I first believed`

# Additional Syntax

Additional Syntax can be used with an # at the beginning of the line, followed by a double point : a space and the value. Each syntax instruction has to be a new line. Possible song annotations are:

* #title
* #author
* #composer
* #ccli-number
* #copyright

With that in mind, Amazing Grace could look like this:

    #title: Amazing Grace
    #author: John Newton
    #copyright: Public Domain
    
    Amazing grace, how sweet the sound`
    That saved a wretch like me`
    I once was lost, but now I am found`
    Was blind, but now I see`
    
    'Twas grace that taught my heart to fear`
    And grace my fears relieved`
    How precious did that grace appear`
    The hour I first believed`