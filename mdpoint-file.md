# The .mdpoint file

`presentation.mdpoint` is a JSON file. It selects the theme and contains each slide's layout, objects, look, animation, and other keys. The presentation's text and slide order are in [slides.md](md-file.md).

The presentation's name is its folder's name. Rename the folder to rename the presentation.

![The shapes slide drawn by MarkdownPoint](images/objects-shapes.png)

This slide's text is in the .md file:

```markdown
<!-- slide: shapes -->

<!-- text: heading -->
Objects and steps==.==

<!-- text: caption -->
The card fades in on the first click.

<!-- notes -->
This slide has two texts, two shapes, and a line with an arrow. It uses the Blank layout. One step fades the card in.
```

The slide's objects and animation are in the .mdpoint file:

```json
{
  "markdownpoint": "1.0",
  "type": "presentation",
  "id": "64ea077f-d2ca-4f8c-9015-61feb4de5cb8",
  "theme": "basic",
  "slides": {
    "shapes": {
      "layout": "blank",
      "scheme": "butter",
      "objects": [
        {
          "id": "heading",
          "type": "text",
          "frame": {"x": 120, "y": 110, "width": 1680, "height": 150},
          "text-style": "title"
        },
        {
          "id": "card",
          "type": "shape",
          "shape-type": "rectangle",
          "frame": {"x": 120, "y": 360, "width": 720, "height": 420},
          "corner-radius": 32
        },
        {
          "id": "dot",
          "type": "shape",
          "shape-type": "ellipse",
          "frame": {"x": 1320, "y": 420, "width": 300, "height": 300},
          "fill": "text"
        },
        {
          "id": "arrow",
          "type": "line",
          "start": {"x": 900, "y": 570},
          "end": {"x": 1260, "y": 570},
          "cap-end": "arrow",
          "stroke-weight": 8
        },
        {
          "id": "caption",
          "type": "text",
          "frame": {"x": 120, "y": 860, "width": 1680, "height": 80},
          "text-style": "body"
        }
      ],
      "steps": [
        {
          "id": "fade-in",
          "name": "Fade in the card",
          "effects": {"card": {"type": "enter", "effect": "fade", "duration": 0.6}}
        }
      ]
    }
  }
}
```

Each key of an object, and each key inside a `frame` or a `transition`, is on a line of its own in saved JSON. A blank line separates one object or override from the next. A line-based merge, such as Git's, can then keep most separate edits apart. Edits to the same or adjacent lines still conflict, and a move and a resize of the same object change adjacent lines. The examples on this page use a more compact layout.

A merge conflict that git leaves in the file is an error. MarkdownPoint shows the line where it starts and won't open the presentation until you resolve it.

Saving preserves the formatting of unchanged parts of the file. Edited parts are written in MarkdownPoint's standard format. Keys are in a fixed order, defaults are left out, and path data uses absolute M, L, C, and Z. A hex color is written in its one spelling, the locale in its canonical form, and a web video's address in the form the reference gives. Most numbers are rounded to six decimal places. A save that changes only text leaves the .mdpoint file unchanged, except for the file's version when the save raises it. In a connected Dropbox or OneDrive account's folder, each save also writes a new `save-id` into the .mdpoint file. The .md file gets the new `save-id` only when it has no `save-id` or the save changes anything in it besides its `save-id`. Otherwise the save puts the .md file's `save-id` in the .mdpoint file's `md-save-id`. “Save a Copy…” and joining a shared presentation write the whole .mdpoint file in the standard format. Run `mdpoint format` to reformat both files.

When MarkdownPoint reads the file, it rounds most numbers to six decimal places. If that changes a number's value, `mdpoint validate` reports one warning for the whole file, and [`files_read`](agent/1/README.md) reports the same warning when it reads the deck's part. MarkdownPoint shows no warning in its window.

## Slides

The keys in `slides` match the slide ids in the .md file, and the .md file sets their order. `layout` selects a layout from the theme. `scheme` selects a color scheme. If it's omitted, the slide uses its layout's scheme. A scheme or override value set on the slide stays even when it equals the inherited value. A later change to the theme doesn't change it. Only a reset removes it. The slide then follows changes to that value in the theme. If the theme you choose with “Change Theme…” lacks a text style the slide names, MarkdownPoint replaces it with the closest style the theme has.

A slide can fill an image, video, chart, or table placeholder with any of the four. For an image or a video, the slide's override sets `file`, as in `"photo": { "file": "media/team.jpg" }`. For a chart or a table, it sets `type` to `chart` or `table`, as in `"photo": { "type": "chart" }`. The Markdown table is then under `<!-- text: photo -->` in the .md file. An override with a `type` can't set `file` to an image or a video. Without a `file` or a `type`, a chart placeholder shows the Markdown table under its id as a chart, and a table placeholder as a table.

A slide can change to a layout that lacks a placeholder the slide filled. When a text placeholder goes away, its words stay under its id. In the slide's override for that id, `placeholder-layout` names the layout they left, as in `"title": { "placeholder-layout": "content-with-header" }`. The words show as that layout's text placeholder, and the override's other changes apply to them. When the override names no layout, or that layout has no text placeholder with that id, the words show in the master's default text box. When the slide changes layout or theme, what filled an image, video, chart, or table placeholder goes into the new layout's placeholder with the same id if that placeholder is any of the four. Otherwise, what filled the old placeholder stays in place as one of the slide's own objects. The Markdown table of a chart or a table stays in the .md file under its marker. The object has the placeholder's id, and its own `placeholder-layout` names the layout it left. The slide has no override for that id. When the slide changes to a layout with a placeholder of that id, the words, image, video, chart, or table go back into it. They keep each setting that differs from the layout they left. Words go only into a text placeholder. An image, a video, a chart, or a table goes into any placeholder but a text one. No other own object goes into a placeholder. When a new layout uses an own object's id for anything else, the object moves to a new id. It then has no `placeholder-layout`.

## Presentation settings

Settings for the whole presentation are next to `slides`:

```json
{
  "markdownpoint": "1.0",
  "type": "presentation",
  "id": "318494ee-4e44-456f-818a-ec761b41fec2",
  "theme": "basic",
  "countdown": 600,
  "image-style": "Flat illustration",
  "swatches": ["#2F7D4F", "#FA7B26"],
  "slides": {
    "close": {"layout": "one-liner"},
    "points": {"layout": "content-with-header", "scheme": "sky"},
    "title": {"layout": "title"}
  }
}
```

`countdown` is how long the talk should take in seconds. The presenter's timer counts down from it. `swatches` are the colors saved for this presentation. A generated image object that names no style of its own uses the style in `image-style`, and a generated background uses `background-image-style`. When either is omitted, no style is used.

## Objects

`objects` lists the slide's objects from back to front. Each object the slide adds has an `id` and a `type`. An object from the layout or master is behind the slide's own objects. To place it among them, list its id as a string. A line has a `start` and an `end`. A group has no `frame`. Its members' frames set where it is. Every other flat object has a `frame`. Its `x` and `y` are the object's position in canvas units. They are measured from the top left of the object's slide. Its `width` and `height` are the object's size. A table's and an audio object's `frame` has only `x` and `y`. A text box that grows to fit its text has no length along a side that grows. A canvas unit is one pixel of the slide at full size. The theme sets that size. Here it is 1920 by 1080.

Text for a text object or shape goes in the .md file under `<!-- text: id -->`. Use the object's id in the marker.

The dot's fill is `text`, a role in the slide's color scheme. The dot changes color with the scheme. A hex color such as `"#FA7B26"` stays the same in every scheme.

Omitted keys use their defaults. The card sets no fill. A shape's default fill is `accent`. The [object reference](reference/1.1.md#objects) lists the required keys, allowed values, and defaults for each object type.

A text box can grow to fit its words, give every digit the same width, and outline its letters:

```json
[
  {
    "id": "grows",
    "type": "text",
    "frame": {"x": 120, "y": 340, "width": 760},
    "text-style": "body",
    "auto-size": "height"
  },
  {
    "id": "figures",
    "type": "text",
    "frame": {"x": 1100, "y": 340, "width": 700, "height": 400},
    "text-style": "body",
    "align": "right",
    "number-spacing": "tabular"
  },
  {
    "id": "outline",
    "type": "text",
    "frame": {"x": 120, "y": 760, "width": 1680, "height": 180},
    "text-style": "display",
    "color": "background",
    "text-stroke": "accent",
    "text-stroke-weight": 0.023438
  }
]
```

![The type slide drawn by MarkdownPoint](images/words-type.png)

`auto-size` names the sides that grow. Here it is the height. The frame then has no height, and the box is as tall as its words. With `number-spacing` set to `tabular`, right-aligned figures line up. `text-stroke` is the color of a stroke around each letter, and `text-stroke-weight` is its thickness in ems of the font size.

A chart draws the Markdown table in its text block:

```markdown
<!-- slide: data -->

<!-- text: title -->
Tables and charts==.==

<!-- text: specs -->
| Size | 1920 × 1080 |
| --- | --- |
| Frame rate | 60 fps |
| Film | MP4 |

<!-- text: sales -->
| Quarter | North | South |
| --- | --- | --- |
| Q1 | 40 | 24 |
| Q2 | 65 | 48 |
| Q3 | 52 | 71 |
| Q4 | 90 | 60 |

<!-- text: visitors -->
| Visitors | Count |
| --- | --- |
| Total | 1280 |

<!-- notes -->
The table's first column is its header (`header-column`), and its first row is a row like the others (`header-row` set to `false`). The chart's `series-colors` give its two series the text and accent colors. The counter rolls its digits (`digits` set to `roll`). With a `progress` of 0.5, it shows the halfway value, 0,640. Its unused leading zero and the comma after it have an opacity of 0.4 (`leading-zero-opacity`).
```

```json
[
  {
    "id": "specs",
    "type": "table",
    "frame": {"x": 120, "y": 340},
    "text-style": "body",
    "column-widths": [380, 380],
    "header-row": false,
    "header-column": true
  },
  {
    "id": "sales",
    "type": "chart",
    "chart-type": "column",
    "frame": {"x": 1000, "y": 340, "width": 800, "height": 420},
    "series-colors": ["text", "accent"],
    "alt": "Sales by quarter: North leads in Q1, Q2, and Q4, and South in Q3."
  },
  {
    "id": "visitors",
    "type": "chart",
    "chart-type": "counter",
    "frame": {"x": 120, "y": 760, "width": 760, "height": 200},
    "progress": 0.5,
    "digits": "roll",
    "leading-zero-opacity": 0.4
  }
]
```

![The data slide drawn by MarkdownPoint](images/words-data.png)

Here the table's first column is its header, instead of its first row. `series-colors` sets the color of each series in the chart. A pie or donut chart uses `category-colors` instead, one for each category. A counter whose `digits` are `roll` rolls its digits into place. Here its `progress` is below 1. The counter then shows its unused leading zeros at `leading-zero-opacity`.

A member names its group in `parent`, and its own `frame` sets its position. To move this group, whose members are shapes, add the same offset to each member's `frame`:

```json
[
  {
    "id": "heading",
    "type": "text",
    "frame": {"x": 120, "y": 110, "width": 1680, "height": 150},
    "text-style": "title"
  },
  {"id": "row", "type": "group"},
  {
    "id": "left",
    "type": "shape",
    "shape-type": "ellipse",
    "parent": "row",
    "frame": {"x": 320, "y": 400, "width": 360, "height": 360},
    "fill": "text"
  },
  {
    "id": "middle",
    "type": "shape",
    "shape-type": "rectangle",
    "parent": "row",
    "frame": {"x": 720, "y": 460, "width": 480, "height": 240},
    "constrain-proportions": false,
    "corner-radius": 32
  },
  {
    "id": "right",
    "type": "shape",
    "shape-type": "rectangle",
    "parent": "row",
    "frame": {"x": 1240, "y": 400, "width": 360, "height": 360},
    "fill": "text"
  }
]
```

![The row slide drawn by MarkdownPoint](images/groups-row.png)

## Images

An image object shows a picture from the presentation's `media/` or `generated/` folder. `exposure`, `contrast`, `saturation`, and `temperature` range from −1 to 1, and `grayscale` from 0 to 1. At 0, the picture is shown as shot. This one has more contrast and color:

```json
{
  "id": "vivid",
  "type": "image",
  "file": "media/hills.png",
  "frame": {"x": 980, "y": 400, "width": 390, "height": 219},
  "contrast": 0.4,
  "saturation": 0.6,
  "alt": "The hills, with more contrast and color"
}
```

![The adjust slide drawn by MarkdownPoint](images/pictures-adjust.png)

A slide's `background` can have an `image` too. The image covers the slide. Its `file` is the picture. With `crop`, it zooms in on a point. With an `opacity` below 1, the scheme's color shows through:

```json
{
  "image": {
    "file": "media/hills.png",
    "crop": {"scale": 1.6, "focal-point": {"x": 0.7, "y": 0.42}},
    "opacity": 0.3,
    "grayscale": 1
  }
}
```

An image with transparency casts its `drop-shadow` in its own shape. Its size and offset are in canvas units. On a text, they are in ems of the text's font size:

```json
{
  "image": {
    "file": "media/sun.png",
    "drop-shadow": {"size": 48, "offset": {"x": 0, "y": 16}, "color": "#000000", "opacity": 0.3}
  }
}
```

<img src="images/pictures-faded.png" alt="The faded slide drawn by MarkdownPoint" width="49%"> <img src="images/pictures-cutout.png" alt="The cutout slide drawn by MarkdownPoint" width="49%">

A generated image starts as a request. The image object or the background's `image` contains its `prompt`, its `image-style`, and whether it asks for a `transparent-background`. `restyle` contains the style applied to a picture: its name, its prompt, and whether its images have transparent backgrounds. These are copied from the style library when the author chooses a style there. MarkdownPoint saves each picture the author generates in `media/` as an ordinary picture. One made elsewhere can be in `generated/`. Once a restyle is applied, `file` is the restyled picture, and `restyled-from` names the picture under it. That picture shows again when the restyle is taken away. The boat has been generated. Its `file` is its picture, and it keeps its prompt to be generated again:

```json
{
  "id": "boat",
  "type": "image",
  "file": "media/boat.png",
  "name": "Red Paper Boat",
  "frame": {"x": 120, "y": 340, "width": 760, "height": 428},
  "stroke": "muted",
  "stroke-weight": 4,
  "stroke-style": "dashed",
  "alt": "A red paper boat",
  "transparent-background": true,
  "prompt": "A red paper boat on calm water",
  "image-style": "Flat illustration"
}
```

The hills have a restyle, and the background's image is still a request:

```json
{
  "id": "chalk",
  "type": "image",
  "file": "media/hills.png",
  "frame": {"x": 1040, "y": 340, "width": 760, "height": 428},
  "alt": "Green hills under a low sun",
  "restyle": {"name": "Chalk", "prompt": "Redraw it in white chalk on a blackboard"}
}
```

```json
{
  "image": {
    "prompt": "Paper leaves cut out along the slide's lower edge",
    "image-style": "Paper cutout",
    "transparent-background": true
  }
}
```

![The generate slide drawn by MarkdownPoint](images/pictures-generate.png)

## Audio and video

A video, an audio object, or a web video starts at a step's `play` cue. With `start-on` set to `slide`, it starts once the transition into its slide has ended, or as the step that first shows it plays. With `media-trim`, only part of a video or audio file plays: from `start` to `end` in seconds. A video's `audio-fade-in` and `audio-fade-out` fade only its sound, in seconds:

```json
{
  "id": "hills",
  "type": "video",
  "file": "media/hills.mp4",
  "frame": {"x": 120, "y": 330, "width": 960, "height": 540},
  "alt": "A slow zoom on green hills under a low sun",
  "audio-fade-in": 0.5,
  "audio-fade-out": 0.5,
  "media-trim": {"start": 1, "end": 5}
}
```

An audio object's `fade-in` and `fade-out` are in seconds:

```json
{
  "id": "chime",
  "type": "audio",
  "file": "media/chord.m4a",
  "name": "Chord",
  "frame": {"x": 1160, "y": 700},
  "start-on": "slide",
  "fade-in": 0.5,
  "fade-out": 1.5
}
```

![The play slide drawn by MarkdownPoint](images/audio-and-video-play.png)

With `soundtrack`, audio files play in order through the whole presentation. With `fade-in` and `fade-out`, the soundtrack fades in as its first file starts and out before its last one ends:

```json
{"files": ["media/chord.m4a", "media/low-chord.m4a"], "fade-in": 2, "fade-out": 3}
```

## 3D

Models, lights, shadow catchers, the floor, and the camera are placed in a 3D space, and a text with a 3D model is drawn in it. A constraint applies a rule to a model or the camera as things move. An `aim` constraint turns a model, or its node named by `node`, toward a target. A `squash-and-stretch` constraint preserves a model's volume while a step scales it:

```json
[{"id": "look", "type": "aim", "node": "shade", "target": "mug", "axis": "-y", "strength": 0.5}]
```

```json
{
  "id": "ball",
  "type": "model",
  "file": "media/ball-22b1e529.glb",
  "name": "Ball",
  "position": {"x": 1660, "y": 160, "z": 0},
  "scale": {"x": 0.18, "y": 0.18, "z": 0.18},
  "constraints": [{"id": "squash", "type": "squash-and-stretch"}],
  "alt": "A rubber ball that bounces to rest beside the mug"
}
```

The camera is defined on the master, and a slide changes it in `overrides`. Its `position` constraint follows an object, and in movies its `motion-blur` blurs everything that moves:

```json
{
  "constraints": [
    {
      "id": "follow",
      "type": "position",
      "target": "mug",
      "axes": ["x"],
      "relative-to-target": false,
      "strength": 0.25
    }
  ],
  "lens-shift": 0,
  "motion-blur": {"shutter-position": "start"}
}
```

![The constraints slide drawn by MarkdownPoint](images/space-constraints.png)

A rotation in degrees applies the heading around y, then the pitch around the object's own x, then the bank around its own z. With `rotation-mode` set to `quaternion`, a rotation is written as w, x, y, and z.

## Steps

`initial` sets a parameter's value at the start of the slide. The parameter is written as `object.parameter`, such as `card.opacity`.

`steps` lists the slide's animation steps in playback order. A step starts on a click by default: its `start` is `on-click`, and the file leaves it out. Set `start` to `with-previous` or `after-previous` to start it with or after the previous step. On the first step, both start it when the slide's transition ends. During a scroll transition, the next slide's first click plays as the slide moves in, regardless of its first step's `start` setting.

`effects` gives an object's entrance, exit, or emphasis in a step by name. In this example, the card is hidden until the first click, then fades in over 0.6 seconds.

`curves` lists animated parameters as `object.parameter`. A parameter's keyframes are in its curve's `keyframes`. Each keyframe specifies a value and a `time` in seconds from the start of the step. To delay a move, set the keyframe's `begin`. A step has no delay of its own. A step with no `min-duration`, or a `min-duration` of 0, lasts as long as its effects, its keyframes, its cues, the paragraphs they bring in, and the later copies of a repeated object. A model's clip makes the step last until the clip ends, until the clip's first pass ends if it repeats, or until a later clip in the step blends in fully and animates everything the earlier clip animates. Several later clips can do that together. When the slide leaves by itself with a transition that carries the models on, a clip in the slide's last click makes its step longer only when an `after-previous` step comes right after that step.

Four settings can repeat motion while a slide is visible: a step's `repeat-count` and `loop`, a curve's `loop`, and an Action clip's `loop`.

## Motion

The [motion example](examples/motion) includes a repeater, named curves and springs, loops, an interrupted move, a curved path, text animations, and transitions. Each slide's presenter notes identify the relevant keys.

<img src="images/motion-curves.png" alt="The curves slide drawn by MarkdownPoint" width="49%"> <img src="images/motion-settings.png" alt="The settings slide drawn by MarkdownPoint" width="49%">

<img src="images/motion-keyframes.png" alt="The keyframes slide drawn by MarkdownPoint" width="49%"> <img src="images/motion-words.png" alt="The words slide drawn by MarkdownPoint" width="49%">

<img src="images/motion-copies.png" alt="The copies slide drawn by MarkdownPoint" width="49%"> <img src="images/motion-arrival.png" alt="The arrival slide drawn by MarkdownPoint" width="49%">

Set a keyframe's `interpolation` to a named curve. To give it settings, use a record with its name in `type`:

```json
[
  {
    "id": "race",
    "name": "Race the curves",
    "min-duration": 3,
    "curves": {
      "dot-bounce.translation.x": {
        "keyframes": {
          "bounce-arrives": {
            "time": 2,
            "value": 540,
            "interpolation": {"type": "bounce", "bounciness": 0.8}
          }
        }
      },
      "dot-elastic.translation.x": {
        "keyframes": {
          "elastic-arrives": {
            "time": 2,
            "value": 540,
            "interpolation": {"type": "elastic", "amplitude": 1.5, "period": 0.5}
          }
        }
      },
      "dot-overshoot.translation.x": {
        "keyframes": {
          "overshoot-arrives": {
            "time": 2,
            "value": 540,
            "interpolation": {"type": "overshoot", "back": 3}
          }
        }
      },
      "dot-spring.translation.x": {
        "keyframes": {
          "spring-arrives": {
            "time": 2,
            "value": 540,
            "interpolation": {"type": "spring", "damping-ratio": 0.72, "response": 0.6}
          }
        }
      }
    }
  }
]
```

## Keys MarkdownPoint doesn't read

An unknown JSON key or value is an error in a file of this MarkdownPoint's version or an earlier one. In a file from a later minor version, such as 1.3, MarkdownPoint keeps the new keys and values when it saves. [Format versions](README.md#format-versions) describes what is preserved on save.

To keep your own data with a presentation, write it in the .md file's [frontmatter](md-file.md#frontmatter). MarkdownPoint preserves the keys there that it doesn't read.
