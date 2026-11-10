# Changing the shape of images and videos

This guide is for anyone writing page content in Strapi. It covers how images
and videos are sized on the portal, how to give one a different shape, and how
to make it fill that shape.

## Linking images and videos

Always use relative links for images and videos uploaded to Strapi. This ensures your media works correctly across different versions of the portal, including development, staging, and production.

A relative link starts with `/uploads/` instead of a full website address. The portal will use the appropriate domain automatically.

**Correct — relative link:**

`![Screenshot of the filters panel](/uploads/filters.png)`

`[Video showing how to use filters](/uploads/filters.webm)`

**Incorrect — absolute link:**

`![Screenshot of the filters panel](https://example.com/uploads/filters.png)`



## What happens automatically

You don't need to do anything for most images and videos.

- **Videos** are shown in a widescreen frame (16:9, the shape of a TV or YouTube video), all at the same width.

- **Images** keep their own shape. They are never cropped or stretched.

When a file's shape doesn't match its frame, the whole picture still shows.
Empty bands fill the leftover space, and nothing is cut off.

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

## Filling the frame

Normally the whole picture shows, with bands around it when it's a different
shape from its frame. To change that, add one of the fit words below inside the
same quotes as the shape, with a space between them:

```
![Screenshot of the filters panel](/uploads/filters.png "square cover")
[Video showing how to use filters](/uploads/filters.webm "cover")
```

The order doesn't matter: `"cover square"` works the same as `"square cover"`.

| Type this      | What it does                                                                    |
| -------------- | ------------------------------------------------------------------------------- |
| `"contain"`    | Shows the whole picture, with bands in any leftover space. This is the default. |
| `"cover"`      | Fills the frame with no bands, trimming whatever goes past the edges.           |
| `"fill"`       | Fills the frame by stretching the picture. Text and faces can look distorted.   |
| `"none"`       | Shows the picture at its own size. Anything outside the frame is cut off.       |
| `"scale-down"` | Like `"contain"`, but never makes the picture bigger than its own size.         |

**Images need a shape word too.** Without one, an image's frame is exactly its
own shape, so there is nothing to fill. Type `"square cover"`, not just
`"cover"`. Videos already have a widescreen frame, so `"cover"` on its own works
for them.

## Going back to the default

Delete the space and the quoted words, so the line ends with `)` again.

## Common mistakes

**The image disappeared and the code shows on the page instead.** Your quotes
are probably curly quotes (“square”). They often appear when text is pasted from
Word, Google Docs or email. Delete them and type straight quotes (`"square"`)
directly in Strapi.

**The image shows as a broken picture.** You've probably left out the space
before the opening quote. Type it as `.png "square")`, not `.png"square")`.

**The shape didn't change.** Use one shape word and, if you like, one fit word.
Anything else, such as `"square crop"` or `"big"`, is shown as hover text and
nothing changes. To crop, use `"cover"`.

**The fit word didn't change anything.** On an image, add a shape word too, such
as `"square cover"`. A fit word also does nothing with `"auto"`, or when the
file is already the same shape as its frame.

**A video added with a `<video>` tag doesn't play, or is the wrong size.** These
steps don't apply to `<video>` tags, and they often can't find the file. Don't
type `<video>` tags yourself. Insert the video from the Media Library instead,
so it looks like one of the lines above.

## Hover text still works

If you want text to appear when someone hovers over an image, put it in quotes
the same way: `![Screenshot](/uploads/filters.png "The filters panel")`. Any
text other than the shape and fit words above is shown as hover text.

Hover text can't be combined with a shape or fit word in the same quotes. Choose
one or the other.

## Tips for screen recordings

- Record at least 768 pixels wide. Smaller recordings are enlarged to match the others and can look slightly soft.
- Record at 1920 × 1080 for the sharpest result. To show a video at its own size instead, add `"auto"`.
- If a recording is almost widescreen but shows thin bands, add `"cover"` to trim them away.

## Describe every image and video

The text in square brackets, such as `[Video showing how to use filters]`, is
what screen readers announce to people who can't see the page. Always say what
the image or video shows, rather than leaving it blank or writing "image" or
"video".
