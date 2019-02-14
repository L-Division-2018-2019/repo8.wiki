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
|1.||Process the layout|
|2.||Place cutting device at initial position|
|3.||Move the cutting device according to the layout|
|4.||Cut accordingly|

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

![gbr](https://user-images.githubusercontent.com/46965295/52763010-0582a900-3040-11e9-9cc4-007a5405edfc.jpg)

## Morphological chart

Alternative means of achieving the functions

|Sl.No|Functions|Mean 1|Mean 2|Mean 3|
|:----|---------|------|------|------|
|1|Input Source|![ac](https://user-images.githubusercontent.com/46965295/52763624-89d62b80-3042-11e9-8290-4476393c97b2.png)|![dc](https://user-images.githubusercontent.com/46965295/52763703-d91c5c00-3042-11e9-9b7a-1b5ae92cedf9.png)||
|2|Movement|![1109905899crank-and-slotted-lever](https://user-images.githubusercontent.com/46965295/52765042-79c14a80-3048-11e9-83a8-1fd8bdbaeab5.jpg)|Sliding mechanism||
|3|Cutting device|Razor blade mechanism|![laser](https://user-images.githubusercontent.com/46965295/52764346-ad4ea580-3045-11e9-9dfe-35c29de14466.JPG)|![rotarty wheel](https://user-images.githubusercontent.com/46965295/52764361-c8211a00-3045-11e9-8a31-35867e4095e3.jpg)|
|4|Punching|![punching 1](https://user-images.githubusercontent.com/46965295/52764522-952b5600-3046-11e9-8949-97ffaac16d9f.jpg)|Drill mechanism|![geneva](https://user-images.githubusercontent.com/46965295/52764455-41b90800-3046-11e9-8b5a-4563a298ddea.jpg)|
|5|Indication|![download](https://user-images.githubusercontent.com/46965295/52763783-2ac4e680-3043-11e9-9986-7ee6baaee647.png)|![beep](https://user-images.githubusercontent.com/46965295/52763727-ff41fc00-3042-11e9-84ea-831a42c879ec.png)|![download 1](https://user-images.githubusercontent.com/46965295/52764757-5944c080-3047-11e9-8e1f-a38e5433cbb6.png)|