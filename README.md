# Code Typewriter

A Quarto extension for revealjs presentations. Give it two or more versions of a code block and it types the differences, top to bottom, with a cursor. Changed lines are edited in place, new lines are typed in, and removed lines are deleted.

![](readme_assets/demo.gif)

The motivation for this extension was to use in slides teaching programming to beginners. Instead of presenting the finished block of code, you can more clearly step through it, helping to draw the eye to what is changing, giving time to talk through each new addition.

## Installing

```bash
quarto add bergam0t/quarto-code-typewriter
```

This installs the extension under the `_extensions` subdirectory. If you're using version control, check this directory in.

Then add the filter to your document or `_quarto.yml`:

```yaml
filters:
  - code-typewriter
```

## Using

Put the versions, in order, inside a `.code-typewriter` div:

````markdown
::: {.code-typewriter}
```{.python}
import streamlit as st

st.slider("Pick a number", 0, 10)
```

```{.python}
import streamlit as st

chosen_value = st.slider("Pick a number", 0, 10)

st.write(f"Chosen value: {chosen_value}")
```
:::
````

The first version shows when the slide appears. Each press of → (or click) plays the next version, like a fragment. ← snaps straight back to the previous version.

Versions can come from files:

````markdown
::: {.code-typewriter}
```{.python}
{{< include code/before.py >}}
```

```{.python}
{{< include code/after.py >}}
```
:::
````

## Captions

Write ordinary markdown after a code block, inside the div, and it becomes the caption of the version above it:

````markdown
::: {.code-typewriter}
```{.python}
name = st.text_input("What's your name?")
```

Ask for a name.

```{.python}
name = st.text_input("What's your name?")

if name:
    st.write(f"Hello, {name}!")
```

Greet them, but only once they've typed something: `name` is `""` until then.
:::
````

While stepping, the caption under the block belongs to the version on screen. It changes as the next version starts typing, and ← takes it back with the code. With `autoplay`, captions follow along. A version with no caption leaves the space empty. The block reserves the height of its tallest caption, and screen readers announce each new one.

Where nothing is typed, you get the final version followed by every caption, as a numbered list. If only one version has a caption, it isn't numbered. This applies:

- with steps switched off (see [fragment-toggle](#works-with-fragment-toggle) below),
- in print view (`?print-pdf`),
- in other formats, such as HTML or PDF.

Anything before the first code block in the div is ignored, with a warning.

See [the captions example](https://bergam0t.github.io/quarto-code-typewriter/#/captions).

## Options

Set options on the div:

| Attribute | Values | Default | Effect | Example |
|---|---|---|---|---|
| `autoplay` | `true`, `false` | `false` | Play every version through automatically when the slide is entered, instead of on each step. | [Autoplay](https://bergam0t.github.io/quarto-code-typewriter/#/autoplay) |
| `emphasis` | `true`, `false` | `true` | Dim unchanged lines while typing and afterwards, as `code-line-numbers` does. | [Without emphasis](https://bergam0t.github.io/quarto-code-typewriter/#/without-emphasis) |
| `emphasis-lasts` | `step`, `typing`, `always`, milliseconds | `step` | How long changed lines stay at full strength while the others are dimmed. `step`: until the next version starts typing. `typing`: lines are only dimmed while characters appear. `always`: lines changed in any version so far stay at full strength. A number: every line returns to full strength that long after typing ends. | [Keeping the emphasis](https://bergam0t.github.io/quarto-code-typewriter/#/emphasis-always) |
| `speed` | milliseconds | `35` | Time per typed character (with a little random variation). Deleting is twice as fast. | [Without emphasis](https://bergam0t.github.io/quarto-code-typewriter/#/without-emphasis) |
| `pause` | milliseconds | `1500` | With `autoplay`, the time between versions. | [Autoplay](https://bergam0t.github.io/quarto-code-typewriter/#/autoplay) |
| `fragment-index` | a whole number |  | The fragment index of the first step; later steps follow on from it. | [Fragment index](https://bergam0t.github.io/quarto-code-typewriter/#/fragment-index) |
| `typed-bold` | `true`, `false` | `false` | Make the typed code bold. | [Styling typed code](https://bergam0t.github.io/quarto-code-typewriter/#/typed-style) |
| `typed-color` | any CSS colour, `none` | `none` | The colour of the typed code. It replaces the syntax colours. | [Whole lines](https://bergam0t.github.io/quarto-code-typewriter/#/typed-line) |
| `typed-highlight` | `true`, any CSS colour, `none`, `false` | `none` | A background behind the typed code. `true` is a translucent yellow. | [Styling typed code](https://bergam0t.github.io/quarto-code-typewriter/#/typed-style) |
| `typed-css` | any CSS declarations, `none` | `none` | Any other styling, e.g. `"font-style: italic"`. It is applied after the options above, so it wins over them. | [Whole lines](https://bergam0t.github.io/quarto-code-typewriter/#/typed-line) |
| `typed-scope` | `chars`, `line` | `chars` | `chars` styles only the characters typed. `line` styles each changed or new line in full. | [Whole lines](https://bergam0t.github.io/quarto-code-typewriter/#/typed-line) |
| `typed-lasts` | `step`, `typing`, `always`, milliseconds | `step` | How long the style stays. `step`: until the next version starts typing. `typing`: only while characters appear. `always`: through every later step. A number: fades out that long after typing ends. | [Whole lines](https://bergam0t.github.io/quarto-code-typewriter/#/typed-line), [Keeping the style](https://bergam0t.github.io/quarto-code-typewriter/#/typed-always) |
| `fit-width` | `true`, `false` | `false` | Make the window as wide as the widest version, instead of the full width of the slide. It keeps that width at every step, and is never wider than the slide. | [Fitting the width](https://bergam0t.github.io/quarto-code-typewriter/#/fit-width) |
| `fit-align` | `left`, `center` | `left` | With `fit-width`, where the window sits. `centre` works too. | [Fitting the width](https://bergam0t.github.io/quarto-code-typewriter/#/fit-width) |

```markdown
::: {.code-typewriter autoplay="true" speed="50"}
```

To set the defaults for a whole document, use YAML. Every option but `fragment-index` can be set this way:

```yaml
code-typewriter:
  emphasis: true
  emphasis-lasts: always
  speed: 50
  autoplay: false
  pause: 1500
  typed-bold: true
  typed-highlight: true
  fit-width: true
  fit-align: center
```

## Styling the typed code

By default, typed code looks like the rest of the block once it's finished. The `typed-*` options make it stand out:

```markdown
::: {.code-typewriter typed-bold="true" typed-highlight="true" typed-lasts="2000"}
```

- Indentation is never styled, in either scope.
- Deleted code isn't styled.
- With `typed-lasts="always"`, the style builds up from step to step. Anything you typed earlier keeps it until it's deleted or retyped, and ← shows only what had built up by that version. With `emphasis` on, earlier typing on an unchanged line is dimmed along with the line; add `emphasis-lasts="always"` to keep earlier changes at full strength too, or set `emphasis="false"` to dim nothing.
- To turn off a document default on one block, set the option to `"none"` (or `"false"`), for example `typed-color="none"`.
- The style is applied to each syntax token on its own, so it can override token colours. CSS that draws a box, such as borders or padding, is drawn around each token separately.
- With a fade, colours and backgrounds fade smoothly. Other properties, such as bold, switch off at once.
- To style the typed code in your own stylesheet, use the `.ct-typed` class. Those rules switch off at once when a fade ends; they don't fade gradually.

## How it works

The Lua filter leaves every version to Quarto, so each one is syntax-highlighted as usual. It then hides all but the first and adds an invisible fragment for each step. The script compares consecutive versions line by line:

- A changed line keeps its matching start and end, and only the middle is deleted and retyped.
- A new line is typed in. Its indentation appears at once.
- A removed line is deleted back to nothing.

Captions are written into the page alongside the versions, and the script shows the one that matches.

The line being edited shows as plain text. Once it's finished, it switches to its highlighted version. The `typed-*` style is then applied again to the same characters.

Because the steps are real Reveal fragments, they:

- mix with your other fragments in document order,
- work with the fragment index in the URL,
- appear on the slide all at once if you jump to it.

The block reserves the height of its tallest version, so the slide doesn't jump as lines come and go. With `fit-width`, it likewise takes the width of its widest version. Quarto's copy button copies the version on screen.

## Works with fragment-toggle

[fragment-toggle](https://github.com/bergam0t/quarto-fragment-toggle) lets a reader switch a deck's steps off, so every slide shows complete (press <kbd>A</kbd>). Add both filters:

```bash
quarto add bergam0t/quarto-fragment-toggle
```

```yaml
filters:
  - code-typewriter
  - fragment-toggle
```

While steps are off, every block shows its final version and nothing types, including `autoplay` blocks. Captions show as a numbered list. A block that is typing when steps are switched off jumps straight to its final version.

When steps are switched back on, the slide on screen stays complete. Other slides step through as usual, and an `autoplay` block plays again the next time its slide is entered.

## Limitations

- **revealjs only.** In other formats the block shows only its final version, with its captions.
- **Display blocks only.** Use `{.python}` blocks, not executed `{python}` cells.
- **`code-line-numbers` is ignored** on the versions. Emphasis takes its place.
- **Print view** (`?print-pdf`) shows the final version of each block.
- **`?fragments=false` without fragment-toggle** shows the final version of each block, but steps can't be switched back on while the deck is open.

## Example

[example.qmd](example.qmd) has a slide for each feature. [See it live](https://bergam0t.github.io/quarto-code-typewriter/), or render it yourself. Each slide has a **Source** tab with the markup that makes it, ready to copy. That markup lives in [examples/](examples/), and the deck includes each file twice: once to run, and once to show.

The deck uses fragment-toggle, which isn't included in this repository, so install that once first:

```bash
quarto add bergam0t/quarto-fragment-toggle
quarto render example.qmd
```

## Generative AI use disclosure and policy

This extension has been written by Claude Opus 5.5.

Unlike my core repositories, where all AI-generated code is reviewed, this is just a small helper for slide generation. I have not reviewed all AI-generated code in this instance, but have tested the resulting extension in my own projects.

We are happy to accept AI-supported contributions to this extension, but reserve the right to reject pull requests which are not felt to add value to the project.

### A note about AI usage from Sammi

I've been coding for over ten years, love the act of coding, and have significant concerns about the ethics and environmental impact of AI. However, I can't deny its utility as a solo maintainer when it comes to making all the features I want to include in my projects a reality. I hope you find these projects useful enough to help offset some of the downsides of AI, and will use them to help do some good in the world, or at least use them to claw back some of your time so you can spend more of it enjoying being human. For my part, I will continue to use AI critically and carefully, and I will try to make environmentally-conscious choices in my personal life to help balance the scales.
