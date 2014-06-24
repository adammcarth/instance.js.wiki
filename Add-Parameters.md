Once you've [setup your first Instance Model](https://github.com/adammcarth/instance.js/wiki/Setup-Guide), you can start adding parameters to it. Parameters can be added in three ways:

1. `.add( attributes );` - Manually add parameters
2. `.addField( names );` - Add parameters automatically from html input fields
3. `.addElement( ids );` - Add parameters automatically from elements in the document

*Note: For the purpose of this guide, we'll assume that our instance is in a variable called* `Comment`:

```javascript
var Comment = new Instance();
```

### `.add( attributes );`
Takes an object with key-value pairs.

```javascript
Comment.add({
   name: "Adam",
   handle: "@adammcarth",
   subscribe: false,
   body: "Hello, world!"
});
```

### `.addField( names );`
Finds html input fields with `name="<name>"`, and continuously updates their current values to the instance's parameters.

```html
<input type="text" name="handle" value="@adammcarth">
<textarea name="comment_body">
  Hello, world!
</textarea>
```

```javascript
// Add a single field (String)
Comment.addField("handle");

// Add multiple fields (Array)
Comment.addField([
   "handle",
   "comment_body"
]);
```

### `.addElement();`
Finds elements in the document with `id="<id>"`, and continuously adds their `innerHtml` values to the instance's parameters.

```html
<div id="price">$12.99</div>
<span id="color">Green!</div>
```

```javascript
// Add a single element (String)
Comment.addElement("price");

// Add multiple elements (Array)
Comment.addElement([
   "price",
   "color"
]);
```