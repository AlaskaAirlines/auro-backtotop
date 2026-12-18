# auro-backtotop

A button that takes people back to the top of a long page.

Key capabilities:
- **Appears after scrolling**: The button always stays hidden near the top of the page and appears in the bottom-right corner once the page is scrolled 400 pixels or more.
- **Expands on hover**: The button always shows only an arrow-up icon until a pointer moves over it, then shows its text.
- **Quieter style**: Set `variant="secondary"` for a less prominent button.

**Example:**
```html
<auro-backtotop>
  <span slot="ariaLabel">Back to top</span>
  Back to top
</auro-backtotop>
```

### Properties and attributes

| Properties | Attributes | Modifiers | Type                     | Default   | Category | Description                                                                                                                                                      |
| ---------- | ---------- | --------- | ------------------------ | --------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| disabled   | disabled   |           | boolean                  |           | ui       | Turns the button off, so it's shown in a muted style and can't be clicked. Doesn't currently stop a tap on a touch screen from scrolling to the top of the page. |
| variant    | variant    |           | `primary` \| `secondary` | `primary` | ui       | Sets the button's visual emphasis. `primary` uses auro-button's strongest style, and `secondary` a quieter one.                                                  |

### Methods

| Name     | Parameters                                                    | Return | Description                                              |
| -------- | ------------------------------------------------------------- | ------ | -------------------------------------------------------- |
| register | `name` (string) - The tag name to register the element under. |        | Registers the element with the browser under a tag name. |

### Slots

| Name      | Category | Description                                                                                                                                                                                   |
| --------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (default) | ui       | Text shown beside the icon while a pointer is over the button, such as "Back to top". Screen readers read the `ariaLabel` slot instead.                                                       |
| ariaLabel | a11y     | Text read by screen readers in place of the visible label, such as "Back to top". Set it on every back-to-top button, because the fallback, "arrow-up", names the icon instead of the action. |

### CSS shadow parts

| Name   | Description                                                                                |
| ------ | ------------------------------------------------------------------------------------------ |
| button | The `auro-button` element that holds the arrow-up icon and text.                           |
| icon   | The `auro-icon` element that shows the arrow-up icon.                                      |
| text   | The `<span>` that holds the text shown beside the icon while a pointer is over the button. |