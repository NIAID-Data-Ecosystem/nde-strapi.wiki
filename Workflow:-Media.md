# Changing the shape of images and videos

This guide is for anyone writing page content in Strapi. It covers how images
and videos are sized on the portal, and how to give one a different shape.

## What happens automatically

You don't need to do anything for most images and videos.

- **Videos** fill the width of the page in a widescreen frame. That's the shape
  of a TV or YouTube video (16:9).
- **Images** keep their own shape. They are never cropped or stretched.

When a file's shape doesn't match its frame, the whole picture still shows.
Light grey bands fill the leftover space, and nothing is cut off.

## Giving an image or video a different shape

When you insert media from the Media Library, Strapi adds a line like one of
these to your text:

```
![Screenshot of the filters panel](/uploads/filters.png)
[Video showing how to use filters](/uploads/filters.webm)
```

Videos sometimes appear without the `!` at the start. Both kinds work the same
way.

To change the shape:

1. Click just before the closing bracket `)` at the end of the line.
2. Type a space.
3. Type one of the shape words below, inside double quotes.

```
![Screenshot of the filters panel](/uploads/filters.png "square")
[Video showing how to use filters](/uploads/filters.webm "landscape")
```

Then save and preview the page to check the result.

## Shapes you can use

| Type this     | Shape                                                       |
| ------------- | ----------------------------------------------------------- |
| `"wide"`      | Widescreen, 16:9. Videos use this unless you change it.     |
| `"landscape"` | Slightly wide, 4:3, like an older TV.                       |
| `"square"`    | Square, 1:1.                                                |
| `"portrait"`  | Tall, 3:4, like a phone held upright.                       |
| `"auto"`      | The file's own shape. Images use this unless you change it. |

For an exact shape, type width and height with a colon between them, for example
`"21:9"` or `"2:1"`.

Capital letters don't matter: `"Square"` works the same as `"square"`.

## Going back to the default

Delete the space and the quoted word, so the line ends with `)` again.

## Common mistakes

**The image disappeared and the code shows on the page instead.** Your quotes
are probably curly quotes (“square”). They often appear when text is pasted from
Word, Google Docs or email. Delete them and type straight quotes (`"square"`)
directly in Strapi.

**The image shows as a broken picture.** You've probably left out the space
before the opening quote. Type it as `.png "square")`, not `.png"square")`.

**The shape didn't change.** Use one shape word only. Anything else, such as
`"square crop"` or `"big"`, is shown as hover text and the shape stays the same.

**A video added with a `<video>` tag doesn't play, or is the wrong size.** These
steps don't apply to `<video>` tags, and they often can't find the file. Don't
type `<video>` tags yourself. Insert the video from the Media Library instead,
so it looks like one of the lines above.

## Hover text still works

If you want text to appear when someone hovers over an image, put it in quotes
the same way: `![Screenshot](/uploads/filters.png "The filters panel")`. Any
text that isn't a shape word is shown as hover text.

## Tips for screen recordings

- **Record at 1920 × 1080.** That's exactly the widescreen shape, so the video
  fills its frame with no grey bands.
- **Avoid small recordings.** Recordings narrower than about 900 pixels are
  enlarged to fill the frame and can look blurry. Record at full size, or add
  `"auto"` to show the video at its own, smaller size.

## Describe every image and video

The text in square brackets, such as `[Video showing how to use filters]`, is
what screen readers announce to people who can't see the page. Always say what
the image or video shows, rather than leaving it blank or writing "image" or
"video".
