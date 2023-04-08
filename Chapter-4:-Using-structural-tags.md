# Using structural tags

Structural tags in HTML are used to define the basic structure and layout of a web page. Here are some of the main structural tags:

1. \<!DOCTYPE>: The declaration is not an HTML tag. It is "information" to the browser about what document type to expect.
2. \<html>: This tag is used to define the root element of an HTML document.
3. \<head>: This tag is used to contain information about the document, such as the page title and meta data.
4. \<body>: This tag is used to define the main content of a web page, such as text, images, and multimedia.
5. \<header>: This tag is used to define the header of a web page, typically containing the logo, navigation links, and other site-wide content.
6. \<footer>: This tag is used to define the footer of a web page, typically containing copyright information and other site-wide content.
7. \<nav>: This tag is used to define the navigation section of a web page, typically containing links to other pages or sections of the site.
8. \<article>: This tag is used to define a self-contained piece of content, such as a blog post or news article.
9. \<section>: This tag is used to define a section of a web page, typically containing related content.
10. \<aside>: This tag is used to define a section of a web page that is related to the main content, but not essential to it, such as a sidebar or related links.

Overall, structural tags provide a way to organize and structure the content of a web page, making it easier to read and navigate for users.

## \<!DOCTYPE> tag

The <!DOCTYPE> tag is an instruction that specifies the version of HTML or XML that a web page is using. It must be the first line in an HTML document and is used by web browsers to determine how to render the page. Here's some more information about the <!DOCTYPE> tag:

1. Syntax: 

The \<!DOCTYPE> tag has a simple syntax. It starts with \<!DOCTYPE>, followed by a space, then the type of document, then (optionally) the version of the document. For example:

```
<!DOCTYPE html>
```

2. Types of document: 

There are several types of documents that can be specified in the <!DOCTYPE> tag. The most common type for HTML documents is html. Other types include xhtml, svg, and mathml. For example:

```
<!DOCTYPE svg>
```

3. Versions: 

Some document types require a version to be specified in the <!DOCTYPE> tag. For HTML documents, the version is typically not required. However, for XHTML documents, the version should be specified as either 1.0 or 1.1. For example:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
```

4. Validation: 

The <!DOCTYPE> tag can also be used to validate the syntax of an HTML document. This is done by specifying a document type that includes a reference to a Document Type Definition (DTD). The DTD describes the structure of the document and can be used by validation tools to check for errors. For example:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN"
  "http://www.w3.org/TR/html4/strict.dtd">
```

> In summary, the <!DOCTYPE> tag is an important part of an HTML document that tells web browsers and other tools what version of HTML or XML is being used, and how the document should be parsed and validated.

To define the different versions of HTML, you need to use the <!DOCTYPE> declaration. Here are some examples of how to define different versions of HTML using the <!DOCTYPE> declaration:

1. HTML5: 

The <!DOCTYPE> declaration for HTML5 is:

```
<!DOCTYPE html>
```

This is the most common <!DOCTYPE> declaration used today.

2. HTML 4.01: 

The <!DOCTYPE> declaration for HTML 4.01 Strict is:

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
   "http://www.w3.org/TR/html4/strict.dtd">
```

This tells the web browser to use the HTML 4.01 Strict DTD for validation.

3. XHTML 1.0: 

The <!DOCTYPE> declaration for XHTML 1.0 Strict is:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
   "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

This tells the web browser to use the XHTML 1.0 Strict DTD for validation.

4. XHTML 1.1: 

The <!DOCTYPE> declaration for XHTML 1.1 is:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
   "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
```

This tells the web browser to use the XHTML 1.1 DTD for validation.

> In summary, you can define different versions of HTML using the <!DOCTYPE> declaration by specifying the document type and, optionally, the DTD. This helps the web browser and other tools know how to interpret and validate your HTML code.

**Browser support**
<table>
<thead>
<tr>
<td>Tag and Attributes</td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_chrome.png">
  <img alt="Google Chrome" src="https://www.w3schools.com/images/compatible_chrome.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_edge.png">
  <img alt="Microsoft Edge" src="https://www.w3schools.com/images/compatible_edge.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_firefox.png">
  <img alt="Mozilla Firefox" src="https://www.w3schools.com/images/compatible_firefox.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_safari.png">
  <img alt="Apple Safari" src="https://www.w3schools.com/images/compatible_safari.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_opera.png">
  <img alt="Opera" src="https://www.w3schools.com/images/compatible_opera.png">
</picture></td>
</tr>
</thead>
<tr>
<td>!DOCTYPE</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
</table>

## \<html> tag

The \<html> tag is the root element of an HTML document, and it is used to define the document type and the basic structure of the web page. It is an essential tag that should be included in every HTML document. 

> The <html> tag is the container for all other HTML elements (except for the [<!DOCTYPE>]

Here are some key features and uses of the <html> tag:

1. Document type declaration:

The \<html> tag is used to declare the document type of the web page using the \<!DOCTYPE> declaration, which specifies the version of HTML being used. For example, \<!DOCTYPE html> is used to indicate that the page is using HTML5.

2. Language attribute:

The \<html> tag can include the lang attribute, which specifies the language of the web page. This can be useful for search engines and other tools that need to understand the language of the content.

3. Head and body sections:

The \<html> tag includes two main sections: the head section and the body section. The head section contains information about the page, such as the title and metadata, while the body section contains the actual content of the page.

4. Encoding declaration:

The \<html> tag can also include an encoding declaration using the charset attribute. This specifies the character encoding used by the web page, which is important for displaying special characters and symbols correctly.

Here is an example of how the \<html> tag is used in an HTML document:

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>My Web Page</title>
  </head>
  <body>
    <h1>Welcome to my web page!</h1>
    <p>This is some sample text.</p>
  </body>
</html>
```

In this example, the \<html> tag is used to define the basic structure of the page and to include the language and encoding declarations. The head section includes a title and a meta tag to specify the character encoding, while the body section contains the actual content of the page in the form of a heading and a paragraph.

### Attributes for \<html> tag

#### accesskey attribute

The accesskey attribute specifies a shortcut key to activate/focus an element. The value must be a single character (a letter or a digit).

> **Warning:** Using accesskeys is difficult because they may conflict with other key standards in the browser. To avoid this problem, most browsers will use accesskeys only if pressed together with the Alt key.

> **Concerns:** Adapting accesskeys to all international languages are difficult. The accesskey value may not be present on all keyboards. Because of these concerns, it is advised not to use accesskeys.

```
<html accesskey="a">
```

**Attribute Values**

A single character that specifies the shortcut key to activate/focus the element

#### class attribute

The class attribute specifies one or more class names for an element. This attribute is mostly used to point to a class in a style sheet. However, it can also be used by JavaScript (via the HTML DOM) to make changes to HTML elements with a specified class.

```
<html class="generic">
```

**Attribute Values**

Specifies one or more class names for an element. To specify multiple classes, separate the class names with a space, e.g. \<span class="left important">. This allows you to combine several CSS classes for one HTML element.

Naming rules:

* Must begin with a letter A-Z or a-z
* Can be followed by letters (A-Za-z), digits (0-9), hyphens ("-"), and underscores ("_")

#### contenteditable attribute

The contenteditable attribute specifies whether the content of an element is editable or not.

>When the contenteditable attribute is not set on an element, the element will inherit it from its parent.

```
<html contenteditable="true">
```

**Attribute Values**

* true: Specifies that the element is editable
* false: Specifies that the element is not editable

#### xmlns

The xmlns attribute specifies the xml namespace for a document.

> The xmlns attribute is required in XHTML, invalid in HTML 4.01, and optional in HTML5.

> The HTML validator at http://w3.org/ does not complain when the xmlns attribute is missing in an XHTML document. This is because the namespace "xmlns=http://www.w3.org/1999/xhtml" is default, and will be added to the <html> tag even if you do not include it.

```
<html xmlns="http://www.w3.org/1999/xhtml">
```

#### data-* attribute

The data-* attribute is a custom data attribute that can be added to any HTML element to store custom data private to the page or application. The * can be replaced with any descriptive name to create a custom data attribute.

For example, suppose we have a web page that displays a list of products, and we want to store some additional data about each product, such as the product ID, price, and description. We can use the data-* attribute to store this additional data as follows:

```
<ul>
  <li data-product-id="1" data-price="10.99" data-description="Lorem ipsum dolor sit amet.">Product 1</li>
  <li data-product-id="2" data-price="19.99" data-description="Consectetur adipiscing elit.">Product 2</li>
  <li data-product-id="3" data-price="5.99" data-description="Sed do eiusmod tempor incididunt.">Product 3</li>
</ul>
```

In this example, we have added three custom data attributes to each <li> element: data-product-id, data-price, and data-description. Each attribute has a different value for each product.

We can then use JavaScript or CSS to access the custom data attributes and perform various actions based on the stored data. For example, we can use JavaScript to display more information about a product when a user clicks on it, or we can use CSS to style different products based on their price or description.

It's important to note that the data-* attribute does not affect the layout or functionality of the web page by itself. It is simply a way to store additional data that can be accessed and manipulated by other scripts or stylesheets.

**Attribute Values**

* Specifies the value of the attribute (as a string)

#### dir attribute

The dir attribute specifies the text directionality of an element's content, either left-to-right (LTR) or right-to-left (RTL). This attribute is often used in internationalization and localization (i18n) to support languages that are written from right to left, such as Arabic, Hebrew, and Persian.

The dir attribute can be added to almost any HTML element and takes two possible values:

ltr: sets the text direction to left-to-right
rtl: sets the text direction to right-to-left

Here are some examples of using the dir attribute:

1. Setting the direction of a paragraph to right-to-left:

```
<p dir="rtl">مرحبا بالعالم</p>
```

2. Setting the direction of an input field to left-to-right:

```
<input type="text" dir="ltr">
```

3. Setting the direction of a whole page to right-to-left:

```
<html dir="rtl">
  <head>
    <title>My Website</title>
  </head>
  <body>
    <h1>مرحبا بالعالم</h1>
    <p>هذا هو موقعي الإلكتروني الرائع</p>
  </body>
</html>
```

**Attribute Values**

* ltr: Left-to-right text direction. (Default if not specified)
* rtl: Right-to-left text direction
* auto: Let the browser figure out the text direction, based on the content (only recommended if the text direction is unknown)

#### draggable attribute

The draggable attribute is used to indicate whether an element can be dragged and dropped by the user. It is a Boolean attribute, meaning that it can have only two values: true and false.

When the draggable attribute is set to auto, the browser determines whether the element should be draggable or not. This depends on several factors, including the element's content and context.

For example, if an image element has a link as its parent, the browser may assume that the image should not be draggable, as the link's primary purpose is to navigate to a new page, not to drag the image. However, if the image element is used as a visual element in a drag-and-drop interface, the browser may assume that the image should be draggable.

Setting the draggable attribute to auto can be useful in cases where the draggability of an element may depend on context and cannot be determined by the author.

Here is an example of how the draggable attribute can be used:

```
<img src="example.png" alt="Example image" draggable="true">
```

In this example, the img element has the draggable attribute set to true, which means that it can be dragged and dropped by the user. If the draggable attribute were set to false, the image would not be draggable.

The draggable attribute can also be set dynamically using JavaScript. Here is an example:

```
<div id="myDiv" draggable="false">Drag me!</div>

<script>
    var myDiv = document.getElementById("myDiv");
    myDiv.addEventListener("dragstart", function(event) {
        event.dataTransfer.setData("text/plain", "This text can be dragged.");
        myDiv.setAttribute("draggable", "true");
    });
</script>
```

In this example, the div element has the draggable attribute set to false initially. When the user starts dragging the element (by clicking and holding the mouse button), the dragstart event is fired, and a data transfer is initiated. The draggable attribute is then set to true using the setAttribute() method. This allows the user to continue dragging the element even after the dragstart event has finished.

**Attribute Values**

* true: Specifies that the element is draggable
* false: Specifies that the element is not draggable
* auto: Uses the default behavior of the browser





**Browser support**
<table>
<thead>
<tr>
<td>Tag and Attributes</td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_chrome.png">
  <img alt="Google Chrome" src="https://www.w3schools.com/images/compatible_chrome.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_edge.png">
  <img alt="Microsoft Edge" src="https://www.w3schools.com/images/compatible_edge.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_firefox.png">
  <img alt="Mozilla Firefox" src="https://www.w3schools.com/images/compatible_firefox.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_safari.png">
  <img alt="Apple Safari" src="https://www.w3schools.com/images/compatible_safari.png">
</picture></td>
<td><picture>
  <source srcset="https://www.w3schools.com/images/compatible_opera.png">
  <img alt="Opera" src="https://www.w3schools.com/images/compatible_opera.png">
</picture></td>
</tr>
</thead>
<tr><td>html</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
<tr><td>accesskey</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
<tr><td>class</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
<tr><td>contenteditable</td><td>4.0</td><td>6.0</td><td>3.5</td><td>3.1</td><td>10.1</td></tr>
<tr><td>data-*</td><td>4.0</td><td>5.5</td><td>2.0</td><td>3.1</td><td>9.6</td></tr>
<tr><td>dir</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
<tr><td>draggable</td><td>4.0</td><td>9.0</td><td>3.5</td><td>6.0</td><td>12.0</td></tr>


</table>