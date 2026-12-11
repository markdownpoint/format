# Format changes

Each minor version of the format adds to the version before it. A file states the earliest version that has everything the file uses. [Format versions](README.md#format-versions) says what an earlier MarkdownPoint does with a file from a later version. When a later version changes how MarkdownPoint draws a file from an earlier version, the later version's entry lists the change under **Changed**.

## 1.1

MarkdownPoint 1.1.0 is the first release that reads version 1.1. See [Reference, version 1.1](reference/1.1.md).

- `beat-grids` in the presentation's `soundtrack` has each soundtrack file's beats and bars under the file's path.
- `default-background-image` sets the `opacity` an image starts with when it's added to a slide's or a theme's background that shows none.
- A text with a 3D `model` can have `squash-and-stretch` constraints. They keep the model's volume as the text scales.
- A `web-page` object shows a web page on a slide. In the show, a web page is live only while it is entirely on the slide and the MarkdownPoint that shows it supports the page's address. Otherwise it shows its `poster`.
- A keyframe's `motion-path` whose `plane` is `xz` bends a 3D position's x and z along the ground.
- A path can have a line's `cap-start` and `cap-end`. A path that is one open contour shows an arrowhead at each end set to `arrow`.
- `tilt` can be set on a table, an image, a video, a shape, a path, an icon, and a chart. In version 1.0, only a text and a group could have it. A tilted object turns as one flat picture about its anchor point. A text drawn by its 3D `model` still turns in 3D.
- A keyframe's `motion-lap` sends an object around a closed path `count` times on the keyframe's move.
- A text or a shape with words can have an `emphasis`. It lights up paragraphs, words, or characters one at a time. They stay lit. A step plays the emphasis with the `emphasis` effect `pieces`. An emphasis's `to` has a `color` for the lit letters, a `text-background` for a band behind the lit words, or both.
- `cursor` in a text's or a shape's `enter` and `exit` sets the typing cursor drawn after the last character shown.

### Changed

Version 1.1 changes how MarkdownPoint draws these even in a file that states version 1.0.

- A text without a 3D `model` is now drawn with its `tilt`. In MarkdownPoint 1.0.2, `tilt` did nothing on such a text.
- With `based-on` set to `character` or `character-and-space`, a code block's characters are now pieces of a text's or a shape's `enter` and `exit` the same way a paragraph's are. MarkdownPoint 1.0.2 showed a code block from the start.
- What is outside a text's or a shape's pieces, such as a quote's rule, now shows from the moment the entrance's first piece shows until the exit's last piece has gone. By word or by character, a list item's marker now appears and disappears with the first piece after it. When a code block's characters are pieces, each of its line numbers does too. In MarkdownPoint 1.0.2, everything outside the pieces showed from the start and stayed. It still shows from the start when the text or the shape has no entrance or no pieces, or when its entrance has `delivery: by-paragraph`.
- A slide's own image, video, chart, or table can have a `placeholder-layout` and the id of an image, video, chart, or table placeholder on the slide's layout. The object now fills that placeholder if it isn't in a group, the theme has the layout its `placeholder-layout` names, and that layout has such a placeholder with the same id. MarkdownPoint 1.0.2 skipped such an object with an `inherited-id-collision` error.
- Everything that moves on a slide is now drawn with the `motion-blur` of the slide's camera. A transition uses the camera's `motion-blur` from the slide it brings in. When that camera has none, the transition uses the camera's `motion-blur` from the slide it leaves. In MarkdownPoint 1.0.2, only the 3D layer blurred.

## 1.0

Version 1.0 is the format's first version, and MarkdownPoint 1.0.0 is the first release that reads it. MarkdownPoint 1.0.2 then added two things to version 1.0. A table can have a `text-direction`, and the .md file can have text between its frontmatter and the first marker. MarkdownPoint 1.0.0 and 1.0.1 refuse a file that has such text or a table with its own `text-direction`. In a slide's override of a filled table placeholder or another inherited table, they ignore a `text-direction` with a warning. Nothing is added to any other version once a MarkdownPoint that reads it is released. See [Reference, version 1.0](reference/1.0.md).
