## Code blocks

Příklad:

✅ V POŘÁDKU:
```js
// Example
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

✅ TAKÉ V POŘÁDKU:
```js
// Příklad
const element = <h1>Ahoj světe</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

❌ ŠPATNĚ:
```js
// Příklad
const element = <h1>Ahoj světe</h1>;
// "root" odkazuje na identifikátor elementu.
// NEPŘEKLÁDAT!
ReactDOM.render(element, document.getElementById('kořen'));
```

❌ TAKTO ROZHODNĚ NE:
```js
// Příklad
const prvek = <h1>Ahoj světe/h1>;
ReactDOM.vykreslit(prvek, dokument.najitPrvekPodleId('kořen'));
```