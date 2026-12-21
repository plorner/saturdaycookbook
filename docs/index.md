--- 
title: "It's Saturday! A Son's Guide to Simple, Low-Kitchen-Impact Cooking"
# subtitle: ""
author: "Dr. Paul S Orner"
date: "2026-12-21"
site: bookdown::bookdown_site
documentclass: book
bibliography: [book.bib, packages.bib]
# url: your book url like https://pkg.yihui.org/bookdown
# cover-image: path to the social sharing image like images/cover.jpg
description: |
  This is a minimal example of using the bookdown package to write a book.
  The HTML output format for this example is bookdown::bs4_book,
  set in the _output.yml file.
biblio-style: apalike
csl: chicago-fullnote-bibliography.csl
cover-image: "images/soninthekitchen.jpeg"
---

# It’s Saturday! A Son’s Guide to Simple, Low-Kitchen-Impact Cooking {-}

<img src="images/adultsoninthekitchenrecolor_fatter.jpeg" alt="" width="80%" style="display: block; margin: auto;" />

A collection of simple recipes that taste great, come together easily, and don't make a mess!

This collection of recipes comes from a son's realization that 1) he loved cooking for the people he loves and 2) the people he loves aren't so in love with the state of the kitchen when he's done. His wife has affectionately dubbed his kitchen persona "Hurricane Paul," and things came to a head when Mom boldly declared: "You're not cooking tomorrow!" But what was tomorrow? "It's SATURDAY!" And that was that.

This is a collection of recipes that are easy to follow and packed with flavor, but just as importantly won't wreak havoc on a dear mother's kitchen. There are no obscure ingredients, and no special kitchen appliances will pop up in these instructions. Most of them involve just one pot. Optional steps that "zhuzh up" a recipe are included, but when life is busy (or you're just having one of those days) the base recipes will never fail to satisfy. 

This is a small way of paying back a loving wife and mother who worked for years, yet never failed to put dinner on the table for her family each night. It reflects a sustained effort to try out multiple approaches to classic recipes, figuring out when shortcuts don't hurt too much, and which steps of a recipe simply can't be omitted.  

And to my loving wife: I'm sorry again about that time crab ended up on the ceiling. It won't happen again. Probably...

With love,\n
Hurricane Paul

This is a _sample_ book written in **Markdown**. You can use anything that Pandoc's Markdown supports; for example, a math equation $a^2 + b^2 = c^2$.

## Usage 

Each **bookdown** chapter is an .Rmd file, and each .Rmd file can contain one (and only one) chapter. A chapter *must* start with a first-level heading: `# A good chapter`, and can contain one (and only one) first-level heading.

Use second-level and higher headings within chapters like: `## A short section` or `### An even shorter section`.

The `index.Rmd` file is required, and is also your first book chapter. It will be the homepage when you render the book.

## Render book

You can render the HTML version of this example book without changing anything:

1. Find the **Build** pane in the RStudio IDE, and

1. Click on **Build Book**, then select your output format, or select "All formats" if you'd like to use multiple formats from the same book source files.

Or build the book from the R console:


``` r
bookdown::render_book()
```

To render this example to PDF as a `bookdown::pdf_book`, you'll need to install XeLaTeX. You are recommended to install TinyTeX (which includes XeLaTeX): <https://yihui.org/tinytex/>.

## Preview book

As you work, you may start a local server to live preview this HTML book. This preview will update as you edit the book when you save individual .Rmd files. You can start the server in a work session by using the RStudio add-in "Preview book", or from the R console:


``` r
bookdown::serve_book()
```



