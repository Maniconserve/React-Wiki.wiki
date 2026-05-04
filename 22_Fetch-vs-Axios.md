Both are used to make HTTP requests (GET, POST, PUT, DELETE) to an API. Axios is a third-party library that makes it simpler than the built-in `fetch`.
 
---
 
## Setup
 
```bash
# fetch — built into the browser, no install needed
 
# axios — needs to be installed
npm install axios
```
 
```jsx
// axios — import at top of file
import axios from 'axios';
```
 
---
 
## Base URL
 
```
https://fakestoreapi.com/products
```
 
---
 
## GET — Fetch All Products
 
```jsx
// fetch
fetch('https://fakestoreapi.com/products')
  .then(res => res.json())       // ← extra step needed to parse JSON
  .then(data => console.log(data));
 
 
// axios
axios.get('https://fakestoreapi.com/products')
  .then(res => console.log(res.data));  // ← data is already parsed
```
 
> With `fetch` you always need `.then(res => res.json())` to convert the response to JSON. Axios does this automatically — the data is directly in `res.data`.
 
---
 
## GET — Single Product by ID
 
```jsx
// fetch
fetch('https://fakestoreapi.com/products/1')
  .then(res => res.json())
  .then(data => console.log(data));
 
 
// axios
axios.get('https://fakestoreapi.com/products/1')
  .then(res => console.log(res.data));
```
 
---
 
## POST — Add a Product
 
```jsx
const newProduct = {
  title: 'New Shirt',
  price: 29.99,
  description: 'A nice shirt',
  category: 'clothing',
  image: 'https://i.pravatar.cc'
};
 
// fetch
fetch('https://fakestoreapi.com/products', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },  // ← must set manually
  body: JSON.stringify(newProduct)                   // ← must stringify manually
})
  .then(res => res.json())
  .then(data => console.log(data));
 
 
// axios
axios.post('https://fakestoreapi.com/products', newProduct)  // ← pass object directly
  .then(res => console.log(res.data));
```
 
> With `fetch` you must manually set the `Content-Type` header and `JSON.stringify` the body. Axios handles both automatically.
 
---
 
## PUT — Update a Product
 
```jsx
const updatedProduct = { title: 'Updated Shirt', price: 39.99 };
 
// fetch
fetch('https://fakestoreapi.com/products/1', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(updatedProduct)
})
  .then(res => res.json())
  .then(data => console.log(data));
 
 
// axios
axios.put('https://fakestoreapi.com/products/1', updatedProduct)
  .then(res => console.log(res.data));
```
 
---
 
## DELETE — Remove a Product
 
```jsx
// fetch
fetch('https://fakestoreapi.com/products/1', {
  method: 'DELETE'
})
  .then(res => res.json())
  .then(data => console.log(data));
 
 
// axios
axios.delete('https://fakestoreapi.com/products/1')
  .then(res => console.log(res.data));
```
 
---
 
## Error Handling
 
This is the biggest difference. `fetch` does NOT throw an error for 404 or 500 responses — it only throws for network failure. Axios throws for any non-2xx status automatically.
 
```jsx
// fetch — 404 does NOT go to catch, you must check manually
fetch('https://fakestoreapi.com/products/999')
  .then(res => {
    if (!res.ok) throw new Error('Product not found'); // ← must check manually
    return res.json();
  })
  .then(data => console.log(data))
  .catch(err => console.log(err.message));
 
 
// axios — 404 automatically goes to catch
axios.get('https://fakestoreapi.com/products/999')
  .then(res => console.log(res.data))
  .catch(err => console.log(err.message)); // ← 404, 500 etc. all caught here
```
 
---
 
## With async/await
 
```jsx
// fetch
async function getProducts() {
  try {
    const res  = await fetch('https://fakestoreapi.com/products');
    const data = await res.json();     // ← extra step
    console.log(data);
  } catch (err) {
    console.log(err.message);
  }
}
 
 
// axios
async function getProducts() {
  try {
    const res = await axios.get('https://fakestoreapi.com/products');
    console.log(res.data);            // ← data ready directly
  } catch (err) {
    console.log(err.message);
  }
}
```
 
---
 
## In a React Component (useEffect)
 
```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';
 
function ProductList() {
  const [products, setProducts] = useState([]);
 
  useEffect(() => {
    // fetch
    fetch('https://fakestoreapi.com/products')
      .then(res => res.json())
      .then(data => setProducts(data));
 
    // axios
    axios.get('https://fakestoreapi.com/products')
      .then(res => setProducts(res.data));
 
  }, []);
 
  return (
    <div>
      {products.map(p => (
        <div key={p.id}>
          <h2>{p.title}</h2>
          <p>${p.price}</p>
        </div>
      ))}
    </div>
  );
}
```
 
---
 
## Comparison Table
 
| | fetch | axios |
|---|---|---|
| Install needed | ❌ Built-in | ✅ `npm install axios` |
| Parse JSON | Manual `.then(res => res.json())` | Automatic — use `res.data` |
| POST body | `JSON.stringify(data)` manually | Pass object directly |
| Content-Type header | Set manually | Set automatically |
| Error on 404/500 | ❌ Must check `res.ok` manually | ✅ Goes to catch automatically |
| Code length | More | Less |
 
---
 
## Which to Use?
 
- **fetch** — fine for simple requests or when you don't want a dependency
- **axios** — better for real projects — less code, automatic JSON, better error handling
---