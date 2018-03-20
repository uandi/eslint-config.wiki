## 19.1 Use soft tabs (space character) set to 4 spaces.
eslint: [`indent`](https://eslint.org/docs/rules/indent.html)

```js
// bad
function foo() {
∙∙let name;
}

// bad
function bar() {
∙let name;
}

// good
function baz() {
∙∙∙∙let name;
}
```

## 19.2 Place 1 space before the leading brace.
eslint: [`space-before-blocks`](https://eslint.org/docs/rules/space-before-blocks.html)

```js
// bad
function test(){
    console.log('test');
}

// good
function test() {
    console.log('test');
}

// bad
dog.set('attr',{
    age: '1 year',
    breed: 'Bernese Mountain Dog',
});

// good
dog.set('attr', {
    age: '1 year',
    breed: 'Bernese Mountain Dog',
});
```

## 19.3 Place 1 space before the opening parenthesis in control statements (`if`, `while`, etc.). Place no space between the argument list and the function name in function calls and declarations.
eslint: [`keyword-spacing`](https://eslint.org/docs/rules/keyword-spacing.html)

```js
// bad
if(isJedi) {
    fight ();
}

// good
if (isJedi) {
    fight();
}

// bad
function fight () {
    console.log ('Swooosh!');
}

// good
function fight() {
    console.log('Swooosh!');
}
```

## 19.4 Set off operators with spaces.
eslint: [`space-infix-ops`](https://eslint.org/docs/rules/space-infix-ops.html)

```js
// bad
const x=y+5;

// good
const x = y + 5;
```

## 19.5 End files with a single newline character.
eslint: [`eol-last`](https://github.com/eslint/eslint/blob/master/docs/rules/eol-last.md)

```js
// bad
import { es6 } from './AirbnbStyleGuide';
  // ...
export default es6;
// bad
import { es6 } from './AirbnbStyleGuide';
  // ...
export default es6;↵
↵
// good
import { es6 } from './AirbnbStyleGuide';
  // ...
export default es6;↵
```

## 19.6 Use indentation when making long method chains (more than 2 method chains). Use a leading dot, which emphasizes that the line is a method call, not a new statement.
eslint: [`newline-per-chained-call`](https://eslint.org/docs/rules/newline-per-chained-call), [`no-whitespace-before-property`](https://eslint.org/docs/rules/no-whitespace-before-property)

```js
// bad
$('#items').find('.selected').highlight().end().find('.open').updateCount();

// bad
$('#items').
    find('.selected').
        highlight().
        end().
    find('.open').
        updateCount();

// good
$('#items')
    .find('.selected')
        .highlight()
        .end()
    .find('.open')
        .updateCount();

// bad
const leds = stage.selectAll('.led').data(data).enter().append('svg:svg').classed('led', true)
    .attr('width', (radius + margin) * 2).append('svg:g')
    .attr('transform', `translate(${radius + margin},${radius + margin})`)
    .call(tron.led);

// good
const leds = stage.selectAll('.led')
        .data(data)
    .enter().append('svg:svg')
        .classed('led', true)
        .attr('width', (radius + margin) * 2)
    .append('svg:g')
        .attr('transform', `translate(${radius + margin},${radius + margin})`)
        .call(tron.led);

// good
const leds = stage.selectAll('.led').data(data);
```

## 19.7 Leave a blank line after blocks and before the next statement.

```js
// bad
if (foo) {
    return bar;
}
return baz;

// good
if (foo) {
    return bar;
}

return baz;

// bad
const obj = {
    foo() {
    },
    bar() {
    },
};
return obj;

// good
const obj = {
    foo() {
    },

    bar() {
    },
};

return obj;

// bad
const arr = [
    function foo() {
    },
    function bar() {
    },
];
return arr;

// good
const arr = [
    function foo() {
    },

    function bar() {
    },
];

return arr;
```

## 19.8 Do not pad your blocks with blank lines.
eslint: [`padded-blocks`](https://eslint.org/docs/rules/padded-blocks.html)

```js
// bad
function bar() {

    console.log(foo);

}

// bad
if (baz) {

    console.log(qux);
} else {
    console.log(foo);

}

// bad
class Foo {

    constructor(bar) {
        this.bar = bar;
    }
}

// good
function bar() {
    console.log(foo);
}

// good
if (baz) {
    console.log(qux);
} else {
    console.log(foo);
}
```

## 19.9 Do not add spaces inside parentheses.
eslint: [`space-in-parens`](https://eslint.org/docs/rules/space-in-parens.html)

```js
// bad
function bar( foo ) {
    return foo;
}

// good
function bar(foo) {
    return foo;
}

// bad
if ( foo ) {
    console.log(foo);
}

// good
if (foo) {
    console.log(foo);
}
```

## 19.10 Do not add spaces inside brackets.
eslint: [`array-bracket-spacing`](https://eslint.org/docs/rules/array-bracket-spacing.html)

```js
// bad
const foo = [ 1, 2, 3 ];
console.log(foo[ 0 ]);

// good
const foo = [1, 2, 3];
console.log(foo[0]);
```

## 19.11 Add spaces inside curly braces.
eslint: [`object-curly-spacing`](https://eslint.org/docs/rules/object-curly-spacing.html)

```js
// bad
const foo = {clark: 'kent'};

// good
const foo = { clark: 'kent' };
```

## 19.12 Avoid having lines of code that are longer than 100 characters (including whitespace).
eslint: [`max-len`](https://eslint.org/docs/rules/max-len.html)

> **NOTE:** Per above, long strings are exempt from this rule, and should not be broken up.

> Why? This ensures readability and maintainability.

```js
// bad
const foo = jsonData && jsonData.foo && jsonData.foo.bar && jsonData.foo.bar.baz && jsonData.foo.bar.baz.quux && jsonData.foo.bar.baz.quux.xyzzy;

// bad
$.ajax({ method: 'POST', url: 'https://airbnb.com/', data: { name: 'John' } }).done(() => console.log('Congratulations!')).fail(() => console.log('You have failed this city.'));

// good
const foo = jsonData
    && jsonData.foo
    && jsonData.foo.bar
    && jsonData.foo.bar.baz
    && jsonData.foo.bar.baz.quux
    && jsonData.foo.bar.baz.quux.xyzzy;

// good
$.ajax({
    method: 'POST',
    url: 'https://airbnb.com/',
    data: { name: 'John' },
})
    .done(() => console.log('Congratulations!'))
    .fail(() => console.log('You have failed this city.'));
```
