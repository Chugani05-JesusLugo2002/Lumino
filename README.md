<div align=justify>

# :student: Lumino

A educational platform where teachers manage lessons, upload content in markdown format and handle student marks. As student, you can request your marks certification and receive it by email and view easily your marks.

## :wrench: Technologies

- `pip`
- `Python`
- `Django`
- `django-rq` package.
- `django-markdownify` package.
- `weasyprint` package.
- `HTML`
- `CSS`
- `Bootstrap 5`
- `JavaScript`  
- `JQuery`

## :star: Features

1. **As student**, manage your subjects easily, inspect the lessons, the content, and find their respective teachers contact.
2. **As teacher**, write your lessons fast using our accesible tools with Markdown support, allowing better customization of your content.

## :book: What we learned

### Redis, Django RQ and decouped tasks

We used the `django-rq` package to create a decouped task for send the mark certification to the student via email. We learned about how use it with Redis and how that feature makes an impact in the application performance.

### PDF generation with Django templates

To send the mark certification, we generate a PDF with that information using Django templates for that. We learned how customize it, adding our signature and own style with CSS.

### Custom Django template tags

To enhance our workflow, we develop some custom Django template tags to use it in the development process, making our job more understandable and clean.

## :eyes: Demostration

<div align=center>

![Homepage screenshot](homepage-screenshot.png)

*Homepage demostration*

</div>

## :question: How run this app?

First, look quickly our system requirements to start the project in: [LuminoDocs - Requeriments](https://chugani05-jesuslugo2002.github.io/LuminoDocs/requeriments.html).

You can find detailed instructions in the documentation site: [LuminoDocs - Installation](https://chugani05-jesuslugo2002.github.io/LuminoDocs/installation.html).

</div>