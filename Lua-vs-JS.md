# Différence entre lua et javascript

- [Learn lua in Y minutes](https://learnxinyminutes.com/docs/lua/)

## variable declaration

```lua
myVar = "foo" -- global var
local foo = "bar" -- local to the current scope
```

## undefined / null
```lua
local myVar = nil
```

## if
```js
if (myVar !== 10) {

}
```

```lua
if myVar ~= 10 then

end

local myBool = true
if not myBool then
end
```

## block code
```js
{
// do work here
}
```

```lua
do
-- do work here
end
```

## iteration
```js
const myObject = {
    foo: "bar"
}
for (const [key, value] of Object.entries(myObject)) {
    console.log(key, value);
}
```

```lua
local myObject = {
    foo = "bar"
}

for k,v in pairs(myObject) do
    print(k, v)
end
```

## array
```js
const arr = [1, 2, 3]
for (const value of arr) {
}
```

```lua
const arr = {1, 2, 3}
for _, v of pairs(arr) do
end

-- or
local arrLength = #arr -- use # to get the length of the array
for index = 1, arrLength do
  print (arr[index])
end
```

## ternary and default value

```js
const foo = cond || defaultValue;
const x = cond ? a : b;
```

```lua
local foo = cond or defaultValue
local x = cond and a or b
```

## class method (or object function)
```js
myClass.method()
```

```lua
myClass:method()
```

## concat string
```js
"stringA" + "stringB"
```

```lua
"stringA" .. "stringB"
```

## function
```lua
function foo(a, ...)
    local args = {...}

    return 1, 2, 3
end

local a, b, c = foo(10, "blabla", "foo")
```