# Paper bag making machine
## Black box representation
![456](https://user-images.githubusercontent.com/46985156/52722158-134d1580-2fd1-11e9-9c9f-21741b719aa4.jpg)


## List of main functions of system

1. Collecting the input (paper) from the user.
2. Accepting the design layout.
3. Cutting the paper according to the layout.
4. Punching holes on the paper.
4. Indicating after completion.

## User interaction system behaviour

### Collecting input

|Steps|User interaction|System behaviour|
|:----|----------------|----------------|
|1.|Load paper|Accept paper|
|2.|Set dimensions and ruler|Set accordingly|
|3.|Input layout|Accept layout|

### Cutting the paper

|Steps|User interaction|System behaviour|
|:----|----------------|----------------|
|1.||Accept layout|
|2.||Process the layout|
|3.||Place cutting device at initial position|
|4.||Move the cutting device according to the layout|
|5.||Cut accordingly|

### Punching the paper

|Steps|User interaction|System behaviour|
|:----|----------------|----------------|
|1.||Accept layout|
|2.||Process the layout|
|3.||Place punching device at initial position|
|4.||Punch the paper|

### Indicate after the completion

|Steps|User interaction|System behaviour|
|:----|----------------|----------------|
|1.||Place the cutting device at default position|
|2.||Notify the user after completion|
|3.|Collect the cut papers||

## Functional tree

![tree 2](https://user-images.githubusercontent.com/46965295/52759254-34455300-3031-11e9-8374-0c3685da4fac.jpg)

## Glass Box Representation

![presentation1](https://user-images.githubusercontent.com/46985156/52732539-7bf2bd00-2fe6-11e9-8665-42b3a2142dab.jpg)

## Morphological chart

Alternative means of achieving the functions

|Sl.No|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|:----|---------|------|------|------|------|
|1|Input Source|AC supply|DC battery|||
|2|Movement|Paper base|Cutting device|Both||
|3|Cutting device|Razor blade|Laser module|Rotary cutter||
|4|Punching|Sharp nail|Drill|||
|5|Indication|LED|Beep sound|Blinking light||