You can remove specific parameters from an Instance. This process is simple:

```javascript
var Order = new Instance();
```

```javascript
// Remove a single parameter (String)
Order.remove("shoes");

// Remove multiple parameters (Array)
Order.remove([
   "shoes",
   "jacket"
]);
```

Attempting to retrieve removed parameters will now return `undefined`...

```javascript
shoes = Order.get("shoes");

console.log(shoes);
// => undefined
```