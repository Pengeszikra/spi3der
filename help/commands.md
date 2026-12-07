# Commands

Enter opens the find box (in the edit mode, where Enter builds, cuts or turns: **Shift+Enter**); a text starting with **/** is a command, the words after it are its argument. **/** alone lists the commands; a command with choices lists them as you type (↑↓ choose, Enter runs, Esc closes); the answer shows for a moment at the bottom.

### `/l name`, `/load`

Open a scene of the + scene list (examples, stories, saved here, online) **alone**: the scene before goes (U brings it back)

### `/merge name`

Add a scene of the list to this one

### `/s name`, `/save`

Save the scene here (no name: the name box, or a dated one)

### `/cloud name`

Save the scene online (the store)

### `/dl`, `/open`, `/new`

Download the scene (.3draft), add one from a file, empty the scene (U brings it back)

### `/forget name`

Forget a scene saved here

### `/svg [width]`

Save the view as an SVG (the svg panel's settings: lit colours, background, edges)

### `/png [size]`

Save the view as a PNG: GPU light, see-through background, cut to the model with a little room (size: its longer side, 1200)

### `/gif [frames] [seconds]`, `/anim …`

Save the motion (the svg panel's turntable or story part) as an animated GIF / SVG

### `/edges`, `/light`, `/studio`, `/smooth`, `/glow`, `/freeze`

Switch it; with `on` or `off` set it

### `/gpu webgpu · webgl · svg`

The renderer

### `/view front · back · left · right · top · bottom · iso`

Look at the scene from there

### `/zen`, `/fit`

Only the model; frame the scene again

### `/mat name`

Choose the material (a list with the colours)

### `/add prism · box · cylinder · cone · pyramid · sphere`

A shape of the chosen material floats at the cross: a click sticks it, Enter keeps it (M then puts down more)

### `/char [random · panel]`

Put a character down (a random one, or the one the Characters panel shows)

### `/text [words]`

Put words down: on the face under the cross, or in front of the camera (Y); without words the text box opens

### `/bool union · subtract · subtract-swap · intersect`

The boolean of the two selected objects (B)

### `/go name` or `/go x y z`

Target an object, or fly to a point

### `/vehicle starship · car · none`

How the camera moves

### `/play`, `/seek seconds`, `/rec`

The story: play / pause, go to a moment; record the moves

### `/legal`, `/legal en`, `/legal hu`

The content disclaimer in the help (without a language: the browser's).

### `/help word`, `/keys`, `/ver`

Search this help (the found paragraph is marked), the keyboard map, the running version
