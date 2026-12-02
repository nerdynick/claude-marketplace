# Images

Screenshots for the guides in `docs/`. Each guide marks the spot for a
screenshot with an HTML comment, which is invisible when the page is
rendered:

```markdown
<!-- screenshot: images/claude/customize-upload-skill.png — what it should show -->
```

## Adding a screenshot

1. Capture it from a real account in your organization, signed in, at a normal window size.
   **Blur or crop out** names, email addresses, chat history, and anything
   else personal or internal.
2. Save it as PNG at the path given in the marker, under this folder, one
   subfolder per agent.
3. Replace the marker with an image, using a path relative to the guide and
   alt text that describes what to click:

   ```markdown
   ![Customize → Skills, with the Upload a skill dialog open](../images/claude/customize-upload-skill.png)
   ```

4. Highlight what to click, as described below.

## Highlighting

Mark what the reader should click with a **red box** (`#E5484D`, rounded
corners) and, where there is more than one step on the picture, a **numbered
red badge** whose number matches the step in the guide. Crop away anything
outside the window or dialog being shown, and say what each number points at
in the alt text.

To show a **wrong turn** (a page people reach by mistake), outline it in
**amber** (`#D97706`) with no number, and say in the text why it's the wrong
place.

Vendors change their interfaces often. When you update a guide's steps,
re-capture its screenshots too.
