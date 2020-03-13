# Browsertools Reference

On this page, you can find more information about the functions included in the `browsertools` package.

## Contents

- [Quick Reference](#quick-reference)
- [Function Reference](#function-reference)
    - [`use_browsertools`](#use_browsertools)
    - [`add_css`](#add_css)
    - [`as_js_object`](#as_js_object)
    - [`clear_inputs`](#clear_inputs)
    - [`console_log`](#console_log)
    - [`console_table`](#console_table)
    - [`hide_elem`](#hide_elem)
    - [`inner_html`](#inner_html)
    - [`refresh_page`](#refresh_page)
    - [`remove_css`](#remove_css)
    - [`remove_element`](#remove_element)
    - [`remove_element_attribute](#remove_element_attribute)
    - [`set_element_attribute`](#set_element_attribute)
    - [`scroll_to_top`](#scroll_to_top)
    - [`show_elem`](#show_elem)
    - [`toggle_css`](#toggle_css)

<span id="quick-reference" >

## Quick Reference

The functions and their arguments and descriptions included in the `browsertools` are listed in the following table. Click on a function name for more information and examples.

| function              | arguments | description | 
| :-------              | :-------- | :---------- |
| [`use_browsertools`](#use_browsertools) | --- | loads the browsertool dependencies into your shiny app (required)
| [`add_css`](#add_css) | `elem`, `css` | add a css class to an element
| [`as_js_object`](#as_js_object) | `x` | a data.frame to convert to javascript object
| [`clear_inputs`](#clear_inputs) | `elem`, `value` | set input values to `value = ""` or a user defined value. 
| [`console_log`](#console_log) | `x` | log values to the browser console
| [`console_table`](#console_table) | `x` | a json object to display in the console; use `as_js_object` function to convert your data before passing into the function
| [`hide_elem`](#hide_elem) | `elem`, `css` | hides an element by adding a class by name or `hidden` 
| [`inner_html`](#inner_html) | `elem`, `string`, `delay` | write values to an element. 
| [`refresh_page`](#refresh_page) |  --- | trigger a page refresh (`history.go(0)`)
| [`remove_css`](#remove_css) | `elem`, `css` | remove a css class from an element
| [`remove_element`](#remove_element) | `elem` | remove an element from the DOM
| [`remove_element_attribute`](#remove_element_attribute) | `elem`, `attr` | remove an attribute from an element
| [`set_element_attribute`](#set_element_attribute) | `elem`, `attr`, `value` | update an attribute of an element 
| [`scroll_to_top`](#scroll_to_top) | --- | scroll to top of page
| [`show_elem`](#show_elem) | `elem`, `css` | show an element by removing a class name or `hidden`
| [`toggle_css`](#toggle_css) | `elem`, `css` | toggle a css class

## Function Reference

The following section provides more information about each function, as well as examples. All functions are written in vanilla javascript. The js code is optimized for use in development or production applications (~2kb). Babel is used to transpile and minify js code.

<span id="use_browsertools">

### use_browsertools

Calling the `use_browsertools` function loads the package's dependencies into your application. This is required for using any function in your app.

#### Use

This function has no input arguments

#### Examples

In the shiny UI, call the function at the beginning.

```r
library(shiny)

# ui.R
ui <- tagList(
    browsertools::use_browsertools(),
    ...
)

# server.R
server <- function(input, output, session) {

}

# app
shinyApp(ui, server)
```

<span id="add_css" />

### add_css

The function `add_css` adds a css classname to an element by ID or class. This may be useful if you want to manipulate the client based on user interaction.

#### Use

This function takes the following arguments

- `elem`: the selector of an html element that you wish to modify
- `css`: the css classname that you wish to add

This function uses js's `querySelector` to for selecting elements. You can you select html elements in a number of ways: ID selectors (e.g., `"#myelem"`), class selectors (e.g.,`some-element`), type selectors (e.g., `select`), attribute selectors (e.g., `input[name="some-input-name"]`), combinators (e.g., `:first-child`), etc.. This function will only select the first element using the selector path. See Mozilla's [CSS Selectors guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) for more information.


#### Examples

Here are a few examples of using the function with different selector types. Let's say there is a block style called `blue-text`.

```r
# ID selector: <p id="myelem">hello, world</p>
add_css(elem = "#myelem", css = "blue-text")

# Class Selector: <p class="text">hello, world</p>
add_css(elem = "text", css = "blue-text")

# Type selector: <p class="text">hello, world</p>
add_css(elem = "p", css = "blue-text")

# Attribute Selectors: <p data-value="hello world">hello, world</p>
add_css(elem = "[data-value='helo world']", css = "blue-text")   # attribute only
add_css(elem = "p[data-value='helo world']", css = "blue-text")  # type + attribute
```

The following example demonstrates how to add a class to an element when a button is clicked.

```r
library(shiny)

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$head(
        tags$style(
            ".large-blue-text {",
            "color: blue;",
            "font-size: 32pt;",
            "}"
        )
    ),
    tags$main(
        tags$h1("Hello world!"),
        tags$p(
            id = "txt",
            "Click the button below to add styling to this sentence."
        ),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "Add Styling"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {
        browsertools::add_css(elem = "#txt", css = "large-blue-text")
    })
}

# app
shinyApp(ui, server)
```

<span id="as_js_object" />

### as_js_object

The `as_js_object` function is useful for transforming R objects to javascript arrays and objects. This is important for linking Shiny and JavaScript libraries. You will need to define a custom handler in order to use it in js.

#### Use

This function has one input argument.

- `x`: an array or data.frame to convert

#### Example

```r
d <- browsertools::as_js_object(iris[1:5, ])
print(d)
# 
# [[1]]
# [[1]]$Sepal.Length
# [1] 5.1
# 
# [[1]]$Sepal.Width
# [1] 3.5
# 
# [[1]]$Petal.Length
# [1] 1.4
# 
# [[1]]$Petal.Width
# [1] 0.2
# 
# [[1]]$Species
# [1] setosa
# Levels: setosa versicolor virginica
# ...
```

<span id="clear_inputs" />

### clear_inputs

This function sets the value text-based inputs to `""` (nothing) or to a value of your choice. Enter one or more elements.

```r
clear_inputs(elem = "#username")
```

<span id="console_log" />

### console_log

`console_log` allows you to send string, value, or object to the browser's console. This is ideal for debugging shiny apps or printing helpful error messages in production applications.

#### Use

This function has one input argument.

- `x`: an R object to send to the browser console (i.e., value, string, array, etc.).

If you would like to display a data.frame in the console, I would recommend using [`as_js_object`](#as_js_object) and [`console_table`](#console_table)

#### Examples

Use this function in the shiny server as written in the following examples.

```r
# in server.R
console_log(x = "Hello, Browser! I am sent from the shiny server.")
```

The following example shows how to use this function using based on client interaction.

```r
library(shiny)

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$main(
        tags$h1("console_log example"),
        tags$p(
            id = "txt",
            "Open the dev console, and then click the button below to print as message to the console."
        ),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "Send Message"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {
        browsertools::console_log(x = "hello, world!")
    })
}

# app
shinyApp(ui, server)
```

<span id="console_table" />

### console_table

The `console_table` function is useful for printing data in the js console in table format. This may be useful for debugging or providing helpful error messages in production apps.

#### Use

This function takes one argument.

- `x`: a converted R object into JS format

To send data to the console. Use the function `as_js_object` to transform data into a javascript object. (See examples)

#### Examples

Convert data before sending using `console_table`.

```r
df <- as_js_object(x = iris[1:5, ])
console_table(x = df)
```

The following example demonstates how to send data to the console when a button is clicked. 

```r
library(shiny)

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$main(
        tags$h1("console_table example"),
        tags$p(
            id = "txt",
            "Click the button below to print a table in the console"
        ),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "Go!"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {

        # convert data
        d <- browsertools::as_js_object(iris[1:5, ])

        # send to console
        browsertools::console_table(d)
        
    })
}

# app
shinyApp(ui, server)
```

<span id="hide_elem" />

### hide_elem

This function hides an element using a corresponding class name of `hidden` or by one of your choice (similar to `remove_css`) and sets the attribute `hidden`. The function is structured this way to allow you to hide elements using other css transformations and to allow for content that needs to be visually hidden. If you have content that you want to hide and it is purely visually, I would recommend using the following markup for the class hidden as opposed to `display: none;`

```css
.hidden {
    position: absolute;
    clip: rect(0, 0, 0, 0);
    clip: rect(0 0 0 0);
    width: 1px;
    height: 1px;
    overflow: hidden;
}
```
The JS function uses `querySelector` so you can enter an id or a class name.

```r
# in r
hide_elem(elem = "#mydiv")
```

You can also tell the function to remove another css class using the `css` argument.

```r
hide_elem(elem = "#mydiv", css = "my-custom-class")
```

See also [show_elem](#show_elem).

<span id="inner_html" />

### inner_html

The function `inner_html` updates the content of an element. You can use either an id or class name. Use the `delay` attribute to add a pause before updating content. This is useful content rendered server-side. The `delay` argument is time in milliseconds.

```r
inner_html(elem = "#mytitle", string = "Hello, world!", delay = 50)
```

<span id="refresh_page" />

### refresh_page

When called in the server, this will refresh the application. 

```r
refresh_Page()
```

<span id="remove_css" />

### remove_css

This function removes a css class from an element by ID or classname

```r
library(shiny)

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$head(
        tags$style(
            ".large-blue-text {",
            "color: blue;",
            "font-size: 32pt;",
            "}"
        )
    ),
    tags$main(
        tags$h1("Hello world!"),
        tags$p(
            id = "txt",
            class = "large-blue-text",
            "Click the button below to remove styling from the text."
        ),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "Remove Text"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {
        browsertools::remove_css(elem = "#txt", css = "large-blue-text")
    })
}

# app
shinyApp(ui, server)
```

### remove_element

Remove an element from the page using an ID or classname.

```r
library(shiny)

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$main(
        tags$h1("Hello world!"),
        tags$p(
            id = "txt",
            "Click the button below to remove this text."
        ),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "Remove Text"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {
        browsertools::remove_element(elem = "#txt")
    })
}

# app
shinyApp(ui, server)
```

<span id="remove_element_attribute" />

### remove_element_attribute

TBD

<span id="scroll_to_top" />

### scroll_to_top

This function resets the current view to the top of the page.

```r
library(shiny)

# define a function that generates n paragraphs of lorem lipsum
lorem_lipsum <- function(n) {
    lorem <- stringi::stri_rand_lipsum(n)
    text <- list()
    lapply(seq_len(length(lorem)), function(index) {
        text[[index]] <<- shiny::tags$p(lorem[index])
    })
    return(shiny::tags$section(text))
}

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$main(
        tags$h1("scroll_to_top example"),
        lorem_lipsum(n = 20),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "To top of page"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {
        browsertools::scroll_to_top()
    })
}

# app
shinyApp(ui, server)
```

<span id="set_element_attribute" />

### set_element_attribute

TBD


<span id="show_elem" />

### show_elem

This function shows an element by id or class name. This function works be removing a class name `hidden` rather than modifying the display properties. In the css file assign a class name `hidden` associated with the element you want to show/hide. If you have content that you want to hide and it is purely visually, I would recommend using the following markup for the class hidden as opposed to `display: none;`

```css
.hidden {
    position: absolute;
    clip: rect(0, 0, 0, 0);
    clip: rect(0 0 0 0);
    width: 1px;
    height: 1px;
    overflow: hidden;
}
```

In R...

```r
show_elem(elem = "#sidebar")
```

You can also specify another class to use.

```r
show_elem(elem = "#sidebar", css = "my-class")
```

<span id="toggle_css" />

### toggle_css

This function toggles a specific class of an element.

```r
library(shiny)

# ui
ui <- tagList(
    browsertools::use_browsertools(),
    tags$head(
        tags$style(
            ".large-blue-text {",
            "color: blue;",
            "font-size: 32pt;",
            "}"
        )
    ),
    tags$main(
        tags$h1("toggle_css example"),
        tags$p(
            id = "txt",
            "Click the button below to toggle the text styling"
        ),
        tags$button(
            id = "btn",
            class = "action-button shiny-bound-input",
            "Toggle Styles"
        )
    )
)

# server
server <- function(input, output, session) {
    observeEvent(input$btn, {
        browsertools::toggle_css(elem = "#txt", css = "large-blue-text")
    })
}

# app
shinyApp(ui, server)
```
