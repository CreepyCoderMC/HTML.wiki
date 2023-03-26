# Things to know before starting

## Don't forget to close the tags

In HTML, it is important to properly close all tags that have a closing tag. If a tag is not closed properly, the browser may not render the page correctly. Here are some examples of properly closing tags:

1. \<p> tag: The \<p> tag is used to define a paragraph. It must be closed with a \</p> tag, like this: 

```
<p>This is a paragraph.</p>
```

2. \<ul> and \<li> tags: The \<ul> tag is used to define an unordered list, while the \<li> tag is used to define each list item. The \<ul> tag must be closed with a \</ul> tag, while each \<li> tag must be closed with a \</li> tag. Here's an example:

```
<ul>
  <li>List item 1</li>
  <li>List item 2</li>
  <li>List item 3</li>
</ul>
```

3. \<a> tag: The \<a> tag is used to define a hyperlink. It must be closed with a \</a> tag. Here's an example:

```
<a href="https://www.example.com">Click here</a> to visit the website.
```

4. \<div> tag: The \<div> tag is used to define a division or section of a web page. It must be closed with a \</div> tag. Here's an example:

```
<div>
  <h2>Section title</h2>
  <p>This is the content of the section.</p>
</div>
```

By properly closing tags, you can ensure that your HTML code is well-formed and can be rendered correctly by browsers.

## Don't forget about the required attributes

Some HTML tags require specific attributes to function properly. Here are some examples of tags and their required attributes:

1. \<a> tag: The \<a> tag is used to define a hyperlink. It requires the href attribute to specify the URL of the link. Here's an example:

```
<a href="https://www.example.com">Click here</a> to visit the website.
```

2. \<img> tag: The \<img> tag is used to insert an image into a web page. It requires the src attribute to specify the URL of the image file. Here's an example:

```
<img src="image.jpg" alt="Alternative text for the image">
```

3. \<input> tag: The \<input> tag is used to create form elements, such as text boxes and buttons. It requires the type attribute to specify the type of input element. Here's an example:

```
<input type="text" name="username" placeholder="Enter your username">
```

4. \<form> tag: The \<form> tag is used to create a form for user input. It requires the action attribute to specify the URL where the form data will be submitted. Here's an example:

```
<form action="submit-form.php" method="post">
  <input type="text" name="username" placeholder="Enter your username">
  <input type="password" name="password" placeholder="Enter your password">
  <input type="submit" value="Submit">
</form>
```

By including the required attributes for each tag, you can ensure that your HTML code is well-formed and can be used effectively to create interactive and engaging web pages.

## Correctly nesting tags

HTML tags need to be nested correctly in order to create well-formed HTML code. Incorrect nesting means that one or more HTML tags are not properly nested within their parent tags. Here are some examples of incorrect nesting with explanations:

1. Incorrectly nested headings:

```
<h1>This is a heading</h2>
<p>This is a paragraph.</p>
```

In this example, the opening tag for the heading is \<h1> but the closing tag is \</h2>. The closing tag should match the opening tag, so it should be \</h1>. This is a common mistake that can lead to rendering issues on some browsers.

2. Incorrectly nested lists:

```
<ul>
  <li>Item 1</li>
  <ul>
    <li>Item 2</li>
    <li>Item 3</li>
  </ul>
  <li>Item 4</li>
</ul>
```

In this example, the second \<ul> tag is nested inside the first \<ul> tag. However, this is not allowed. A nested list should be contained within a list item (\<li>). Therefore, the correct way to nest this list would be:

```
<ul>
  <li>Item 1
    <ul>
      <li>Item 2</li>
      <li>Item 3</li>
    </ul>
  </li>
  <li>Item 4</li>
</ul>
```

3. Incorrectly nested divs:

```
<div>
  <p>This is a paragraph.</p>
  <div>
    <h2>This is a heading.</h2>
  </p>
</div>
```

In this example, the closing tag for the inner \<div> tag is \</p>, which is incorrect. The inner \<div> should be closed with \</div>.

Incorrect nesting can cause rendering issues and affect the accessibility of your web page. Therefore, it is important to pay attention to proper nesting when creating HTML code.

## Improper use of attributes

HTML attributes provide additional information about HTML elements. However, improper use of attributes can cause issues with the validity of the HTML code, and can also negatively affect accessibility and usability. Here are some examples of improper use of attributes with explanations:

1. Using the title attribute for non-descriptive content:

```
<a href="#" title="Click here">Learn more</a>
```

In this example, the title attribute is being used to provide additional information about the link. However, the information provided by the title attribute should be a tooltip that describes the content of the link. Instead, the attribute is being used to provide non-descriptive content ("Click here"), which can be confusing for users who rely on screen readers.

2. Using the style attribute for inline CSS:

```
<p style="font-size: 16px;">This is a paragraph.</p>
```

In this example, the style attribute is being used to apply inline CSS to the paragraph element. While this is technically allowed, it can make the HTML code harder to read and maintain. It is generally recommended to use an external CSS file or internal styles instead of inline styles.

3. Using the alt attribute incorrectly:

```
<img src="image.png" alt="picture">
```

In this example, the alt attribute is being used to provide a generic description of the image ("picture") instead of a descriptive text alternative that conveys the content and function of the image. This can negatively affect accessibility for users who rely on screen readers or have visual impairments.

It is important to use attributes correctly and appropriately in order to ensure that your HTML code is valid, accessible, and maintainable. Always follow best practices and guidelines when using HTML attributes.

## Using semantic markup

Semantic markup is the practice of using HTML elements that convey meaning and structure to the content on a web page. When web developers use semantic markup, it makes the HTML code more readable, understandable, and accessible to both humans and machines. Here are some examples of not using semantic markup with explanations:

1. Using div for everything:

```
<div class="header">
  <div class="logo">
    <img src="logo.png">
  </div>
  <div class="menu">
    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </div>
</div>
```

In this example, the div element is being used for everything, which does not provide any meaning or structure to the content. This can make it difficult for search engines, screen readers, and other automated tools to understand the purpose and organization of the content. A better approach would be to use semantic HTML elements such as header, nav, and ul to provide structure and meaning to the content.

2. Using table for layout:

```
<table>
  <tr>
    <td><img src="image1.png"></td>
    <td><img src="image2.png"></td>
    <td><img src="image3.png"></td>
  </tr>
</table>
```

In this example, the table element is being used for layout purposes, which is not the intended use of the element. This can make it difficult for screen readers and other assistive technologies to understand the content, and can also negatively affect the performance of the web page. A better approach would be to use CSS layout techniques such as flexbox or grid to create the desired layout.

4. Using non-descriptive element and class names:

```
<div class="box">
  <span class="icon"></span>
  <h2 class="heading">Lorem Ipsum</h2>
  <p class="text">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
</div>
```

In this example, the element and class names (box, icon, heading, and text) do not provide any meaningful information about the content. This can make it difficult for users who rely on screen readers to understand the content and context of the web page. A better approach would be to use descriptive element and class names that convey the meaning and purpose of the content, such as card, image, title, and description.

In summary, using semantic markup can greatly improve the accessibility, usability, and maintainability of HTML code. It is important to use HTML elements and attributes appropriately and meaningfully to convey the structure and meaning of the content on a web page.

## Don't overuse or misuse formatting tags

Overusing or misusing formatting tags is a common mistake in HTML development that can lead to code that is difficult to read, maintain, and understand. Here are some examples of overusing or misusing formatting tags:

1. Using \<b> and \<i> for emphasis:

```
<p>This sentence is <b>bold</b> and this one is <i>italicized</i>.</p>
```

In this example, the \<b> and \<i> tags are being used for emphasis, which is not the intended use of these tags. The better approach would be to use the \<strong> and \<em> tags, which are specifically designed for semantic emphasis:

```
<p>This sentence is <strong>bold</strong> and this one is <em>italicized</em>.</p>
```

2. Using \<br> for spacing:

```
<p>This is the first line.<br>This is the second line.</p>
```

In this example, the \<br> tag is being used to create line breaks and spacing between paragraphs. The better approach would be to use CSS to control the spacing and layout of the content:

```
<p>This is the first line.</p>
<p>This is the second line.</p>

/* CSS */
p {
  margin-bottom: 1em;
}
```

3. Using \<font> for text styling:

```
<p><font color="red">This text is red and bold.</font></p>
```

In this example, the \<font> tag is being used to style the text with a specific color and font weight. The better approach would be to use CSS to style the text:

```
<p style="color: red; font-weight: bold;">This text is red and bold.</p>

/* CSS */
p {
  color: red;
  font-weight: bold;
}
```

In summary, overusing or misusing formatting tags can lead to HTML code that is difficult to read, maintain, and understand. It is important to use HTML tags appropriately and semantically and to use CSS to control the styling and layout of the content on a web page.

## Testing the code

Not testing the code is a common mistake made in HTML development that can lead to errors, bugs, and inconsistencies in the code. Here are some examples of not testing the code:

1. Not checking the code in different browsers:

HTML code can behave differently in different web browsers, so it is important to test the code in multiple browsers to ensure that it is displaying correctly. For example, a web page that looks fine in Google Chrome may not look the same in Internet Explorer or Mozilla Firefox.

2. Not validating the code:

Validating the HTML code ensures that it meets the standards set by the World Wide Web Consortium (W3C) and that it is free of syntax errors. Not validating the code can lead to errors that may cause the web page to display incorrectly or not at all.

3. Not checking for broken links:

Broken links can occur when a link points to a page or resource that does not exist. Not checking for broken links can lead to a poor user experience and may cause users to leave the website.

4. Not testing the responsiveness of the web page:

With the increasing use of mobile devices, it is important to test the responsiveness of the web page to ensure that it displays correctly on different screen sizes and resolutions. Not testing the responsiveness of the web page can lead to a poor user experience and may cause users to leave the website.

In summary, not testing the code is a common mistake made in HTML development that can lead to errors, bugs, and inconsistencies in the code. It is important to test the code in different browsers, validate the code, check for broken links, and test the responsiveness of the web page to ensure that it is displaying correctly.

## Multiple attributes in tags

A tag can have multiple attributes. You can specify multiple attributes for a single HTML tag by including them inside the opening tag, separated by spaces.

Here is an example of an HTML tag with multiple attributes:

```
<a href="https://www.example.com" target="_blank">Link to Example</a>
```

In this example, the \<a> tag has two attributes: href and target. The href attribute specifies the URL that the link points to, and the target attribute specifies how the link should open (in this case, in a new tab or window).

You can include as many attributes as necessary for a given HTML tag, as long as they are valid attributes for that tag according to the HTML specification.

## What are parent and child tags

In HTML, parent and child tags refer to the relationship between nested HTML tags.

A parent tag is an HTML tag that contains one or more child tags. In other words, it is the outer tag that encloses one or more inner tags. The parent tag defines a larger section of content that may contain other HTML elements.

A child tag, on the other hand, is an HTML tag that is contained within a parent tag. It is an inner tag that is nested within the parent tag. The child tag can be used to add specific content or styling within the larger section defined by the parent tag.

For example, in the following HTML code:

```
<div>
  <h1>Hello World!</h1>
  <p>This is a paragraph of text.</p>
</div>
```

The \<div> tag is the parent tag, which contains two child tags: the \<h1> tag and the \<p> tag. The content of the child tags (the heading and the paragraph) are contained within the larger section defined by the parent \<div> tag.

It's important to note that not all HTML tags can be used as parent or child tags. Some HTML tags are standalone and do not contain or be contained by other tags.